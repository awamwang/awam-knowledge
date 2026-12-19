# Runbook — Incremental Desensitization + Recall

> Operational guide for the M3 pipeline (`sync → sanitize → materials → build_index`) and
> the downstream BM25 recall, verified end-to-end against both the **live `logseq-main`
> config** and an **isolated mock project**. This document records the exact commands that
> were run, the output that proves "it works", the environment gotchas, and the security
> gaps observed while running.
>
> **Code baseline:** `origin/main` = `69d6791` ("检索内核通用性加固"), on top of `2eab76b`
> ("脱敏/索引默认全量 + 白/黑名单配置", 2026-11-25). ⚠️ **These two commits changed the
> sanitize / index defaults** — the new default is **full-scope** (`note_dirs=[]` ⇒ every dir
> is treated as notes unless a `note_dirs` whitelist is set; `build_index` likewise full-scans
> the root unless `include_dirs`/`skip_dirs` narrow it). An earlier revision of this runbook
> measured the gaps on the pre-generality code (`91a6bcc`) and has been re-verified here.
> `rules.json` / `sanitize_lib.py` (the tokenization kernel) were unchanged in those two commits;
> the rule-level gap **G-3 is fixed (2026-12-19)** by a new trailing rule
> `mail_auth_code_bare16_lower` (see §9 G-3); G-1 is largely **closed by the new default** and
> survives only as a config-consistency caveat for whitelist sources.

Scope: the **desensitization side** produces a sanitized *work copy*; the **recall side**
indexes and searches that work copy. The two sides share the index-root convention; with the
new defaults they mostly agree (both full-scope), but they use **separate lists**, so a source
that narrows `note_dirs` without also narrowing `build_index.include_dirs` re-opens G-1.

---

## 0. Windows console gotcha (read this first)

The pipeline and step scripts print progress glyphs (`↻` for changed, `⚠`, `✗`). The
self-tests survive only because they call `sys.stdout.reconfigure(encoding="utf-8")`. A
plain run on a default Windows console (`cp936`/GBK) aborts with:

```
UnicodeEncodeError: 'gbk' codec can't encode character '\u21bb' ... illegal multibyte sequence
```

This is a **console encoding limitation, not a pipeline bug** — it aborts before `sanitize`
even runs, so no writes happen. Workaround (documented decision): force UTF-8 stdout for
every invocation.

```bash
# Bash / Git-Bash
export PYTHONIOENCODING=utf-8
# PowerShell
$env:PYTHONIOENCODING = "utf-8"
```

Prefix every `python -m awam_knowledge.…` example below with this, or set it once per shell.

---

## 1. Prerequisites

- **Python 3.10+** (stdlib only — the M3 pipeline has zero third-party deps; `mini_yaml`
  replaces PyYAML). Verified on 3.12.8.
- **Node 18+** only if you use the Node recall scripts (`code/smoke-index.js`,
  `code/eval-recall.js`). Recall also has a Python trunk (`eval_recall.py`).
- The package import path: run from the repo root with `PYTHONPATH=src`, or
  `pip install -e .` to get the `awam-knowledge-*` console scripts.

```bash
cd <repo>/awam-knowledge
export PYTHONPATH=src PYTHONIOENCODING=utf-8
```

---

## 2. Directory model (know these five roots)

Config lives under the **user config home** and is split so that nothing secret ever sits
next to the uploadable work copy.

```
<KM_CONFIG_HOME>                      # $KM_CONFIG_HOME or %USERPROFILE%\.knowledge-manager-skills
  settings.yaml                       # global defaults: data_root / secrets_root / private_backup_dir
  sources/<id>.yaml                   # one per real source (source, note_dirs, state.last_sync …)
  config/{rules,whitelist,exclude}.json   # global config layer (seeded from builtin on first wizard)
<data_root>/<id>                      # WORK COPY — sanitized in place; safe to feed vector DB / cloud / private Git
<secrets_root>/<id>/                  # SECRET MATERIALS — salt, map.json, bw-import, reports; NEVER upload
  (default <KM_CONFIG_HOME>/.km/<id>)
<private_backup_dir>/<id>/            # restore materials copied out for offline backup
```

Data-root resolution priority (no default): `--data-root` → `$KM_DATA_ROOT` (or legacy
`$DESENS_DATA_ROOT`) → `settings.yaml: data_root`. Secrets root priority: `--secrets-root` →
per-source `secrets_root` → `settings.yaml` → `<KM_CONFIG_HOME>/.km`.

---

## 3. Path A — Run incremental desensitization + recall on an EXISTING source

This is the "已有配置，增量跑一遍" flow. Example uses the live source `logseq-main`.

### A.1 Confirm the source is registered

```bash
python -m awam_knowledge.entry --list
# id  name  source  last_sync   → shows the last sync stamp (e.g. 2026-11-20T17:09:52)
```

### A.2 Dry-run the whole pipeline (read-only, prints the incremental plan)

```bash
python -m awam_knowledge.km_pipeline --id logseq-main
```

Expected shape (this is what a real incremental run looks like):

```
增量计划：新增 2　改动 3　未变 743　源中已删除 0
  [＋] logseq/bak/pages/<邮箱账户页>/<timestamp>.Desktop.md
  [↻] pages/<env 账户页>.md
  ...
notes_processed: 432   unique_tokens: 0   (dry-run of an already-clean copy reports 0 new hits)
files_scanned: 434  journals: 80  pages: 354   [build_index --dry-run, full-scope default]
```

Nothing is written in dry-run. The sync plan counts come from the source manifest
(size + mtime_ns, falling back to sha256), so only genuinely new/changed files are re-copied.

### A.3 Apply (writes real data — see the sandbox note in §6)

```bash
python -m awam_knowledge.km_pipeline --id logseq-main --apply
```

Steps, in order (each is also runnable standalone — see §7 for which `--data-root` each takes):

1. **sync** — copy new/changed files from the read-only source into the work copy; deleted
   files batch-reported (`--deleted keep|remove`; `remove` soft-moves to `<secrets>/<id>/superseded/`).
2. **sanitize** — **in place** on the work copy; stable `[REDACTED:label:hash]` tokens;
   original values go only into `<secrets>/<id>/vault/map/map.json` + `bw-import-*.json`.
3. **materials** — copy salt/map/literals/config to `<private_backup_dir>/<id>/` (offline media).
4. **build_index** — write the bypass sidecar (`index.json`, `journal-date-map.json`,
   `block-refs.json`, `index-report.md`) into the work copy root; **does not rewrite `.md`**.

Success marker: `全流程完成。请按上面的「备份建议」处置工作副本与还原材料。`
Any step failing prints `未完成：N 步失败` and names them — do **not** treat that as a complete run.

### A.4 Recall over the sanitized work copy

Recall reads the **work copy**, never the raw source. Point the index root at it:

```bash
export KM_DATA_ROOT="<data_root>"       # the data_root from settings.yaml (external volume)
export KM_SOURCE_ID="logseq-main"        # else defaults to logseq-main, or settings.yaml: source_id

# Quick look (Node) — prints ingest stats + top-5 per query, uses index.json titles if present
node code/smoke-index.js --queries "向量检索|倒排索引"

# Baseline eval (Python trunk) — BM25 + title×4, 20-line chunks, CJK bigram + ASCII words
python -m awam_knowledge.eval_recall \
    --queries-json code/queries-t18.json --topn 50 --k 1,3,5,10 --title-weight 4 \
    --md-out out-recall.md > out-recall.json
```

The index-root guard (`index_root.resolve`) **refuses a path listed in `KM_RAW_ROOTS`** unless
you pass `--allow-raw-source`, so you cannot accidentally index the un-desensitized original.

On the live copy this run gave: corpus 435 md / 765 chunks / 31,630 vocab, file
Recall@1 = 7/10 (the 3 misses are explained in §8, and none is caused by desensitization).

---

## 4. Path B — Onboard a NEW source (wizard → pipeline → recall)

```bash
# 1) wizard: create config + directories for one source (dry-run first is optional)
python -m awam_knowledge.wizard \
    --source "<real-source-dir>" \
    --data-root "<data_root>" \
    --secrets-root "<secrets_root>" \
    --private-backup-dir "<offline_backup_dir>" \
    --id "<source-id>" \
    [--note-dirs journals,pages] [--all-text] [--on-deleted ask] [--force]

# 2) pipeline dry-run, then apply
python -m awam_knowledge.km_pipeline --id "<source-id>"
python -m awam_knowledge.km_pipeline --id "<source-id>" --apply

# 3) recall (same env as A.4, but set KM_SOURCE_ID to the new id)
export KM_DATA_ROOT="<data_root>" KM_SOURCE_ID="<source-id>"
python -m awam_knowledge.eval_recall --queries-json <queries>.json --title-weight 4
```

Scope model (post-`2eab76b`): the default is **full-scope** — with `note_dirs` empty,
`classify()` treats **every** non-blacklisted directory as a note, so a plain Markdown KB needs
no configuration to be fully sanitized. Set `note_dirs` only to **narrow** (whitelist mode: those
dirs become notes, everything else is `skip`). For a Logseq graph you can pin
`note_dirs: [journals, pages]` to reproduce the old口径 — but if you do, also set
`build_index.include_dirs: [journals, pages]`, otherwise `build_index` (default full-scan) and the
BM25 corpus will index the non-note dirs **raw** (this is exactly gap G-1). `--all-text` is now a
compat flag. The wizard seeds the global config layer from the builtin templates only when
absent, so editing `<KM_CONFIG_HOME>/config/rules.json` takes effect for all sources; use a
per-source `<secrets_root>/<id>/config/` override only to diverge one source.

---

## 5. Mock / rehearsal recipe (fully isolated — recommended before touching live data)

This is exactly what was run to validate the flow. It uses a throwaway `KM_CONFIG_HOME`, so
it never reads or writes the real `logseq-main` config, source, or secrets.

```bash
MOCK="$(mktemp -d)/km-mock"; mkdir -p "$MOCK"
export KM_CONFIG_HOME="$MOCK/kmhome" PYTHONIOENCODING=utf-8 PYTHONPATH=src
# Build a tiny real-source with journals/ pages/ assets/ docs/ logseq/bak/ and fake creds…
python -m awam_knowledge.wizard --source "$MOCK/real-source" --data-root "$MOCK/data" \
    --secrets-root "$MOCK/secrets" --private-backup-dir "$MOCK/backup" --id mock-demo
python -m awam_knowledge.km_pipeline --id mock-demo            # dry-run
python -m awam_knowledge.km_pipeline --id mock-demo --apply    # full run
KM_DATA_ROOT="$MOCK/data" KM_SOURCE_ID="mock-demo" \
    python -m awam_knowledge.eval_recall --queries-json <mock-queries>.json --title-weight 4
```

Observed (all green, on `origin/main` `69d6791`, default **full-scope**):

- First apply: sync copied **12** files; sanitize tokenized **13** unique values
  (`kw_assignment` ×7, `llm_api_key` ×2, `private_key_block` ×1, `github_token` ×1,
  `conn_string_password` ×1, `mail_auth_code_bare` ×…); `docs/ignored.md` is now **processed as a
  note** (no longer skipped) — this is the `2eab76b` default change; build_index → 9 docs
  (2 journals + 7 pages, full-scan of the root); recall file@1 = **8/8 = 1.0**, MRR 1.0;
  `logseq/bak` correctly **skipped** in the corpus (`skipped_dirs=['logseq/bak']`).
- Incremental + idempotency (verified separately on the pre-rebuild fixture): editing the source
  produced a **1 new / 1 changed / N unchanged** sync delta with exactly the new tokens added and
  the existing tokens **unchanged** (map stable), and a no-op re-apply gave **0 new tokens**
  (`unique_tokens=0`). Token stability is independent of the scope default because
  `rules.json` / `sanitize_lib.py` were not changed.
- G-3 (as measured on `69d6791`, before the 2026-12-19 fix) reproduced here: the mock's bare
  `qrsabcdefghilmno` token (fake) was **not** in `map.json` even in full-scope mode → confirms the
  rule blind spot was scope-independent. After the fix, the same value is tokenized by
  `mail_auth_code_bare16_lower`; re-check on your own work copy / fixture.

A ready-made copy of this fixture is checked out at
`<workspace>/km-mock-demo/` (rebuilt on `69d6791`) — inspect `data/mock-demo/pages/凭据管理.md`
for tokens in place and the `qrsabcdefghilmno` G-3 demo, and `data/mock-demo/logseq/bak/…` for the
G-2 raw-backup-in-work-copy demo.

---

## 6. Sandbox / permission note (QXC)

From the QoderWork **sandbox**, truncating writes (`open(path, "w")`) to `data_root`,
`secrets_root`, and `private_backup_dir` **outside the connected directories** fail with
`PermissionError [Errno 13]` even though `sync`'s file creates succeed and the target files are
not read-only. Reads/listings work. So an **`--apply` against real paths must run either as the
host user, or after granting the containing directory write access**. In the operator's own
terminal this is a non-issue (that is the normal way this pipeline is run). Recall and the
self-tests are read-only / temp-only and run fine in-sandbox.

---

## 7. Standalone step commands (and their `--data-root`)

When running steps individually, note the data-root each expects — the pipeline wires these
for you, but manual step debugging must match:

| Step | Command | `--data-root` means | key extra args |
|---|---|---|---|
| sync | `python -m awam_knowledge.km_sync --id <id>` | the DATA root (work copy lives under it) | `--apply`, `--deleted keep\|remove`, `--json` |
| sanitize | `python -m awam_knowledge.km_sanitize` | the **SECRETS dir** `<secrets>/<id>` (salt/map/rules/exclude read from there) | `--root <work> --out <work> --in-place --note-dirs … --apply --with-assets --all-text` |
| materials | `python -m awam_knowledge.km_materials --id <id>` | the DATA root | `--apply` |
| build_index | `python -m awam_knowledge.km_build_index --id <id>` | the DATA root | `--dry-run`, `--root <work>` overrides `--id`, `--write-frontmatter` (default off) |

`sanitize --in-place` is auto-enabled when `--root == --out`. `build_index` never rewrites `.md`
by default (protects sanitize idempotency); `--write-frontmatter` does mutate bodies — use only
on a throwaway copy.

---

## 8. What "success" looks like (verification checklist)

- [ ] **Idempotency**: after a no-op `--apply`, `unique_tokens == 0` and `map.json` token count
      is unchanged; existing `[REDACTED:…]` tokens do not drift. (Adding a rule does not change
      old tokens; **reordering** rules does — `token = f(rule_name, original_value)`.)
- [ ] **Incremental**: sync reports only real deltas (`新增/改动`), not a full re-copy.
- [ ] **Separation**: no original secret value appears in the work copy; each maps to a token
      in `<secrets>/<id>/vault/map/map.json`. (Grep the work copy for a known value → 0 hits,
      except for the G-2 `logseq/bak` raw backup; the G-3 16-char lowercase blind spot is fixed
      since 2026-12-19.)
- [ ] **Recall**: `corpus.read_failures == 0`; topically strong queries hit at rank 1.
      Explain every miss before concluding — on the live run the 3 misses were:
      Q09/Q10 (their gold pages `个人知识库.md` / `凭据管理.md` are absent from this KB snapshot)
      and Q06 (English→Chinese cross-language, a known BM25 lexical limit, not a sanitize effect).
      **None of the misses is caused by the `[REDACTED]` tokens.**

---

## 9. Gaps found during this run (decision needed — do not silently "fix" in code)

The flow **works end-to-end** on `origin/main` `69d6791`; these are coverage/scope issues to
decide on, in priority order. Status was re-checked after the `2eab76b` default-scope change.

### G-1 · Desensitization scope ≠ recall scope (MEDIUM — largely closed by the new default)

- **Post-`2eab76b`: the default is full-scope.** With `note_dirs=[]`, `sanitize` treats every
  non-blacklisted directory (including `docs/`) as a note, so a default source no longer leaves
  `docs/` unsanitized — **the original leak is closed**. `build_index` likewise defaults to a
  full scan of the root.
- **The residual risk is config inconsistency.** If a source sets a `note_dirs` whitelist (e.g.
  the live `logseq-main` keeps `note_dirs:[journals,pages]`), `sanitize` narrows to those dirs
  while `build_index` (full-scan) and the BM25 corpus (`DEFAULT_EXCLUDES = logseq\bak, .recycle,
  .git, node_modules, .km, vault` — unchanged) still **index the non-note dirs raw**: a
  `docs/*.md`, a root `*.md`, and even the generated `index-report.md` enter the corpus
  un-tokenized. Verified: the mock, when pinned to `note_dirs:[journals,pages]`, indexed
  `docs/ignored.md` + `index-report.md` into recall; rebuilt with the new default those get
  sanitized.
- **Mitigation**: when you narrow `note_dirs`, **also** set `build_index.include_dirs` to the same
  dirs (the `2eab76b` knob) so index + recall scope matches sanitize; or leave the default
  full-scope; or align the recall `--exclude` with `config/exclude.json`. Don't keep sensitive
  text outside the note dirs at all.

### G-2 · `logseq/bak/**` copied raw into the work copy — **FIXED (2026-12-02)**

- **Was**: `sync` did not exclude `logseq/bak`, so raw editor-backup `.md` (with credentials)
  landed in the "已脱敏，可上 Git/网盘" work copy. `sanitize`/`build_index`/recall all skipped it,
  so it never entered search — but it sat raw on disk and leaked on upload.
- **Fix**: `logseq/bak/**` + `logseq/bak` added to the default sync exclude in
  `km_config.DEFAULT_SETTINGS["defaults"]["sync"]["exclude"]`; pinned by a `km_config --selftest`
  assertion. New/seeded configs now never copy backups into the work copy.
- ⚠️ **Propagation caveat**: `load_settings` merges the *user's* `settings.yaml`
  `defaults.sync.exclude` by **replacing** the default list (deep_merge on lists), so an
  **existing** `settings.yaml` must also list `logseq/bak` (or the source's `sync.exclude`) for
  this to bite — the code default alone won't retroactively fix a hand-written settings file.
  Any `logseq/bak/…` **already** copied into an existing work copy must be removed once
  (safe-delete; re-sync will not re-add it after the exclude).

### G-3 · Rule blind spot for bare low-char-class tokens (MEDIUM) — **FIXED 2026-12-19**

- `high_entropy_token` (L3) requires **≥3 char classes**; `mail_auth_code_bare` (L2) requires a
  preceding `授权码/客户端授权码/…` keyword + 16 letters.
- A **bare 16-char all-lowercase** credential with no keyword adjacency matched neither → stayed
  raw **inside a processed note** and **surfaced in recall snippets**.
- Observed on the live source: a bare 16-char all-lowercase mail auth code sitting inside a
  processed `env-*` account note was absent from `map.json` and appeared verbatim in a recall
  snippet (its value is deliberately not reproduced here). Reproduced in the mock with a
  clearly-fake 16-char lowercase placeholder token (see `凭据管理.md`).
- **Fix (2026-12-19)**: `rules.json` v6 adds `mail_auth_code_bare16_lower`
  (`(?<![A-Za-z0-9])[a-z]{16}(?![A-Za-z0-9])`) as the **last** rule (after
  `high_entropy_token`), so it only catches bare values no earlier rule claims and existing
  tokens are unchanged. Pinned by `sanitize_lib --selftest` (bare hit, 17-char no-hit,
  keyword-adjacent still `mail_auth_code_bare`) and `tests/km_check.py` (end-to-end redaction).
  Safety net unchanged: false positives (rare standalone 16-letter lowercase English words) use
  `restore.py` (fill back) and `config/literals.json` (pin known secrets) — per the
  "宁可过度脱敏" strategy.

### G-4 · Windows console crash (LOW, documented)

- See §0. Not a code change in this pass (decision: document the `PYTHONIOENCODING=utf-8`
  workaround). Optionally harden later by reconfiguring stdout at each `main()` entry.

---

## 10. End-to-end self-check (no real data, safe to run anywhere)

```bash
PYTHONPATH=src python tests/km_check.py                 # M3 pipeline sandbox, 39 checks (wizard→…→build_index, idempotency + incremental)
PYTHONPATH=src python tests/generality_check.py         # 2eab76b: full-scope sanitize + build_index 白/黑名单
PYTHONPATH=src python tests/generality_search_check.py  # 69d6791: 检索内核通用性（黑名单大小写/环路防护）
PYTHONPATH=src python -m awam_knowledge.eval_recall --selftest
PYTHONPATH=src python -m awam_knowledge.sanitize_lib --selftest   # desensitization kernel, 45 (2026-12-19 起含 G-3 规则断言)
PYTHONPATH=src python -m awam_knowledge.km_config --selftest      # 26 (+ defaults note_dirs=[] / build_index)
PYTHONPATH=src python -m awam_knowledge.mini_yaml --selftest      # 40
```

`km_check.py` is the closest thing to a "does the whole flow still work" gate; it passed **38/38**
on `origin/main` `69d6791` (was 37 on `91a6bcc`).
