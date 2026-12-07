# awam-knowledge 扩展使用指南（`awam.knowledge`）

> 本指南讲「把本扩展装进 A File Manager（AFM）并使用」，面向最终用户与集成者。
> 本项目独立运行、脱敏管道与召回评测见 [README](../README.md)。
> 四个 AFM 官方扩展的使用指南统一放在各自项目的 `docs/usage.md`。

## 1. 扩展定位

本地 Markdown / Logseq 知识库的**内容检索后端**（BM25 + 标题权重 ×4），并代理脱敏体系的
保险库（vault）人机通道。作为 AFM 扩展时（`extensionKind: service`），AFM 搜索面板的知识
源与知识页都经它取数：

- 检索：`POST /search`（命中块做「见保险库 / [REDACTED:]」引用提取，可按文件去重）；
- 知识页全文：`POST /doc`（索引根下文档全文，服务端强制路径边界、2 MiB 上限）；
- 保险库通道：`POST /vault/status|reveal|unlock|lock`（明文只出现在 `reveal` 响应体，不写日志）。

## 2. 安装与启用（AFM 内）

1. 打开 AFM「扩展」页，进入商店，安装 **awam 知识库**（`awam.knowledge`）；
2. **安装即启用**：装完直接落 `Enabled`；同一个 id 再装一次就是更新；
3. 依赖：纯 Python stdlib，无需第三方依赖安装。

## 3. 功能与入口

| 入口 | 说明 |
| --- | --- |
| 扩展页「知识库」分区 | 扩展自带 Webview 页面：服务在线状态、托管启动、索引根 / 保险库配置状态、配置表单 |
| 搜索面板「知识」源 | 内容检索走 `/search`；结果打开知识页渲染全文 |
| 命令面板 `knowledge.open` | 跳转扩展页「知识库」分区 |

## 4. 配置

| 配置项 | 生效设置键 | 说明 |
| --- | --- | --- |
| 知识库服务地址 | `power.awamKnowledgeServiceUrl` | 默认 `http://127.0.0.1:18790`；托管模式只读 |
| 知识库服务口令 | `power.awamKnowledgeServiceToken` | `Bearer KM_SERVICE_TOKEN`，常量时间比较；未设置服务启动即退出 |
| 知识库数据根 | `power.awamKnowledgeDataRoot` | `KM_DATA_ROOT`，索引根为 `<data_root>/<source_id>` |
| 知识库源 id | `power.awamKnowledgeSourceId` | `KM_SOURCE_ID`（如 `logseq-main`） |
| 保险库脚本路径 | `power.awamKnowledgeSecretScript` | `KM_SECRET_SCRIPT`，指向脱敏体系 `agent_secret.py` 人机通道 |
| 保险库通道口令 | `power.awamKnowledgeSecretAgentToken` | `KM_SECRET_AGENT_TOKEN` |
| 保险库源 id | `power.awamKnowledgeSecretId` | `KM_SECRET_ID` |
| 预加载知识库 Provider | `power.providerPreloadKnowledge` | 默认开：启动时预加载知识 Provider |

## 5. 后端服务与端口

| 项 | 值 |
| --- | --- |
| sidecar | `awam-knowledge-http`：`src/awam_knowledge/__main__.py` |
| 默认监听 | `http://127.0.0.1:18790`（`KM_SERVICE_PORT`） |
| 鉴权 | 除 `/health` 外全部 `Bearer KM_SERVICE_TOKEN` |
| 索引根约定 | `KM_DATA_ROOT/KM_SOURCE_ID` → 回退 `~/.knowledge-manager-skills/settings.yaml`；**拒绝真源**（命中 `KM_RAW_ROOTS` 未传 `--allow-raw-source` 直接退出，码 2） |

## 6. 故障排查

- **服务离线**：点页面上的启动按钮（`managed_dependency_ensure`）。
- **检索无结果**：确认 `data-root` / `source-id` 指向**脱敏工作副本**（真源路径会被拒绝），
  且副本内已有可索引 Markdown。
- **保险库引用不可用**：检查 `secret-script` / `secret-agent-token` / `secret-id` 三项配置；
  `BW_SESSION` 会随进程环境透传（Bitwarden 外部命令密钥源）。
- **Windows 控制台报 `UnicodeEncodeError`**：先 `set PYTHONIOENCODING=utf-8` 再直跑服务，
  详见 [RUNBOOK.md](RUNBOOK.md) §0。

## 7. 相关文档

- [README](../README.md)：索引根约定、MCP server、脱敏管道（M3）、自检清单
- [RUNBOOK.md](RUNBOOK.md)（运行手册）· [OPEN-ISSUES.md](OPEN-ISSUES.md) · [RESEARCH.md](RESEARCH.md)
- AFM 侧：`docs/feature-pack-format.md`（扩展清单与分发格式）
