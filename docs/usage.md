# awam-knowledge 扩展使用指南（`awam.knowledge`）

> 本指南讲「把本扩展装进 A File Manager（AFM）并使用」，面向最终用户与集成者。
> 本项目独立运行、脱敏管道与召回评测见 [README](../README.md)。
> AFM 安装包内操作手册的权威副本随 A File Manager 仓维护在 `packs/knowledge/docs/usage.md`；本文件是上游仓库侧的同步副本，修改 AFM 手册请以权威副本为准。

## 1. 扩展定位

本地 Markdown / Logseq 知识库的**内容检索后端**（BM25 + 标题权重 ×4），并代理脱敏体系的
保险库（vault）人机通道。作为 AFM 扩展时（`extensionKind: service`），AFM 搜索面板的知识
源与知识页都经它取数：

- 检索：`POST /search`（命中块做「见保险库 / [REDACTED:]」引用提取，可按文件去重）；
- 知识页全文：`POST /doc`（索引根下文档全文，服务端强制路径边界、2 MiB 上限）；
- 保险库通道：`POST /vault/status|reveal|unlock|lock`（明文只出现在 `reveal` 响应体，不写日志）。

检索的索引来自**脱敏工作副本**（`<data_root>/<source_id>`），不在 AFM 内直接挂载明文真源目录。
建库作业（真源 → 脱敏工作副本 → 索引）在 AFM 扩展页以 GUI 提供（ADR 0040）：先试运行再正式
建库，默认增量同步。

## 2. 安装与启用（AFM 内）

1. 打开 AFM「扩展」→ Packs，从商店安装 **awam 知识库**（`awam.knowledge`）；
2. **安装即启用**：装完直接落 `Enabled`；同一个 id 再装一次就是更新；
3. 在扩展页点击「连接 / 启动」拉起托管服务；服务已在运行时按钮变为「重启」（停掉自启实例
   再拉起，使改过的 `KM_*` 配置生效）；
4. 依赖：纯 Python stdlib，无需第三方依赖安装，由 AFM 共享 Python 运行时执行。

## 3. 功能与入口

| 入口 | 说明 |
| --- | --- |
| 扩展页「知识库」分区 | 扩展自带 Webview 页面，自上而下四段：服务与连接、内容与索引（含建库作业）、保险库、检索接入 |
| 建库作业 | 选真源目录 → 按真源路径末两级自动派生源 id 与工作副本 → 先「试运行（dry-run）」预览，再「正式建库（apply）」；默认增量同步，已建库则按钮为「更新库」。源 id 写回设置，无需手填（ADR 0043）；目标疑似换源时给出旧 token 可能无法还原的警告 |
| 搜索面板「知识」源 | 内容检索走 `/search`；结果打开知识页渲染全文 |
| 命令面板 `knowledge.open` | 跳转扩展页「知识库」分区 |

> 改过连接参数后服务不会自动重启，页面会提示点「重启服务」使新 `KM_*` 环境变量生效（ADR 0043）。

## 4. 配置

| 配置项 | 生效设置键 | 说明 |
| --- | --- | --- |
| 知识库服务地址 | `power.awamKnowledgeServiceUrl` | 托管端口自动生成、只读；默认 `http://127.0.0.1:18790` |
| 知识库服务口令 | `power.awamKnowledgeServiceToken` | 托管注入、只读；`Bearer KM_SERVICE_TOKEN` 常量时间比较，未设置服务启动即退出 |
| 知识库数据根 | `power.awamKnowledgeDataRoot` | `KM_DATA_ROOT`，索引根为 `<data_root>/<source_id>` |
| 知识库源 id | `power.awamKnowledgeSourceId` | `KM_SOURCE_ID`，按真源自动派生、建库写回，无需手填 |
| 保险库脚本路径 | `power.awamKnowledgeSecretScript` | `KM_SECRET_SCRIPT`，指向脱敏体系 `agent_secret.py` 人机通道 |
| 保险库通道口令 | `power.awamKnowledgeSecretAgentToken` | `KM_SECRET_AGENT_TOKEN` |
| 保险库源 id | `power.awamKnowledgeSecretId` | `KM_SECRET_ID` |
| 预加载知识库 Provider | `power.providerPreloadKnowledge` | 默认开：启动时预加载知识 Provider |
| 建库真源目录 | `power.awamKnowledgeBuildSourcePath` | 建库作业选中的真源，持久化供下次使用 |
| 建库工作副本目录 | `power.awamKnowledgeBuildWorkCopyPath` | 建库作业落点，默认 `<data_root>/<source_id>` |

## 5. 后端服务与端口

| 项 | 值 |
| --- | --- |
| sidecar | `awam-knowledge-http`：`src/awam_knowledge/__main__.py`（共享 Python 运行时，`PYTHONPATH=src`） |
| 默认监听 | `http://127.0.0.1:18790`（`KM_SERVICE_PORT`，被占用时顺延） |
| 鉴权 | 除 `/health` 外全部 `Bearer KM_SERVICE_TOKEN` |
| 索引根约定 | `KM_DATA_ROOT/KM_SOURCE_ID` → 回退 `~/.knowledge-manager-skills/settings.yaml`；**拒绝真源**（命中 `KM_RAW_ROOTS` 未传 `--allow-raw-source` 直接退出，码 2） |

## 6. 故障排查

- **服务离线**：点页面上的「连接 / 启动」；仍失败看托管状态 `lastError`。
- **检索无结果 / 索引为 0**：确认数据根 / 源 id 指向**脱敏工作副本**（真源路径会被拒绝），
  且已通过建库作业「正式建库」；刚改过数据根 / 源 id 时点「重启服务」。
- **建库失败**：查看结果行的退出码与输出；真源不能与数据根、工作副本相同；换源时旧 token
  可能无法还原。
- **保险库引用不可用**：检查 `secret-script` / `secret-agent-token` / `secret-id` 三项配置；
  `BW_SESSION` 会随进程环境透传（Bitwarden 外部命令密钥源）。
- **Windows 控制台报 `UnicodeEncodeError`**：先 `set PYTHONIOENCODING=utf-8` 再直跑服务，
  详见 [RUNBOOK.md](RUNBOOK.md) §0。

## 7. 相关文档

- [README](../README.md)：索引根约定、MCP server、脱敏管道（M3）、自检清单
- [RUNBOOK.md](RUNBOOK.md)（运行手册）· [OPEN-ISSUES.md](OPEN-ISSUES.md) · [RESEARCH.md](RESEARCH.md)
- AFM 侧：`docs/feature-pack-format.md`（扩展清单与分发格式）、`docs/adr/0040`（建库作业 GUI）、
  `docs/adr/0043`（连接参数与环境生效）
