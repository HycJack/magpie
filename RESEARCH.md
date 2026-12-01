# magpie 代码研究笔记

> 研究对象：`yetone/magpie`（HycJack fork，与上游同步）
> 官网：https://usemagpie.ai · License: MIT

## 一句话定位

菜单栏里的「AI Agent 模型调度中心」：一个 Go 写的单二进制应用，把机器上所有编程 agent
（Claude Code、Codex、Gemini CLI、OpenCode、DSH 等 23 个）的模型选择收敛到一个界面，
背后跑一个本地 LLM 网关（`127.0.0.1:3425`），实现「哪家订阅有额度就用哪家」。

## 项目概况

| 维度 | 数据 |
| --- | --- |
| 语言/规模 | Go 1.26，419 个 .go 文件 / 8.7 万行，其中 191 个是测试文件（近一半是测试） |
| 前端 | 无框架纯 HTML/CSS/JS（app.js 260KB、routing.js 95KB、i18n.js 107KB），经 Wails v3 beta 跑在系统 webview |
| 体积 | 含桌面端 <15MB；纯 CLI 版 7MB（CGO_ENABLED=0 交叉编译 6 平台） |
| 依赖 | 刻意极少：bubbletea（TUI）、gjson/jsonc（配置编辑）、go-toml、wails、modernc sqlite（纯 Go 无 cgo） |

## 核心架构（internal/ 下 22 个包）

```
┌─ agent (23个agent适配器) ──改写各agent的配置文件（外科手术式）
│
├─ gateway (74文件) ★核心 ── 本地网关 127.0.0.1:3425
│    对外说 4 种 API：OpenAI Chat / OpenAI Responses / Anthropic Messages / Gemini
│    对内转发给 provider，协议不合就在 IR 层翻译（流式/工具调用/思考/图片全套）
│
├─ provider (112文件) ── 供应商管理 + 「订阅即供应商」
│    读 Claude Code 的 Keychain、Codex 的 auth.json、Copilot、Grok、Devin…
│    按 agent 自己的方式刷新 token 并写回，不复制凭据
│
├─ edit ── JSON/JSONC/TOML/YAML 最小化编辑器（保注释、保顺序、原子写）
├─ gui ── Wails 桌面/托盘 + magpie web（浏览器访问，WSL/SSH 可用）
├─ tui ── bubbletea 终端版   ├─ library ── instructions/MCP/skills 分发到所有 agent
├─ backup/davsync ── AES-256-GCM 加密备份 + WebDAV 多机同步
└─ usage / redact / update / netproxy …
```

## 最有意思的三个设计

### 1. IR 中间表示的协议翻译（internal/gateway/ir.go）

所有 4 种 API 先解析成统一的 `Request/Message/Part/Event`（Part 有
text/image/tool_call/thinking/web_search 等种类），回复再从 IR 编码成目标协议。
推理力度（effort）有跨协议归一化：Anthropic 的 thinking budget ↔ OpenAI 的
effort 等级互相映射（`budgetOf`/`effortOfBudget`）。

### 2. Claude 订阅的「进程桥接」（internal/gateway/claude_subscription.go）

Claude 订阅不走 OAuth token 直连 API——Anthropic 会按请求内容做订阅资格审查，
别的 agent 的 system prompt 会被当成第三方流量。magpie 的方案是驱动真正的
`claude` 二进制：

- 调用方的工具注册成一个 stdio MCP server（internal/claudebridge/mcp.go），
  `tools/call` 阻塞住，等调用方下一轮 HTTP 请求带回 `tool_result` 再放行；
- 一轮结束后 Claude Code 进程不退出、stdin 保持打开（最长 20 分钟，最多缓存
  6 个），下一轮只喂增量内容——prompt 缓存还能命中；
- 还处理了「Claude Code 串行发 MCP 调用而客户端并行回结果」的乱序问题（early map）。

### 3. 外科手术式配置编辑（internal/edit/json.go）

改 agent 配置只动改的那一个键：用 jsonc 把注释 blank 成等长副本让 gjson 偏移
1:1 映射回原字节，注释/键序/缩进全保留，原子写入。TOML/YAML 同理。

## 每个请求的旅程

1. agent 把 base URL 指向网关，模型名拼成 `provider/model`（或 `group/<id>`），
   token 随便填（只监听 loopback）；
2. 网关按 User-Agent/token 识别来源 agent，路由组按策略
   （smart=有额度且快续期的优先 / order / rotate / usage）选成员，
   quota 不足自动 fallback；
3. 协议不合就 IR 翻译，流式透传；用量记入 sqlite；
4. `/v1/magpie/quotas` 还暴露余额 API，让 agent 自己也能查余额选路。

## 与 DeepSeek Harness（dsh）的集成

internal/agent/dsh.go 读取 `$DSH_HOME`（默认 `~/.dsh`）下的 `config.yaml` 或
0.1.5+ 的 `profiles/<name>/cordis.patch.yml`，通过 patch 条目把 `llm-deepseek`
的 endpoint 指向网关、key 写进 `~/.dsh/.env` 的 `MAGPIE_API_KEY`，并管理
`agent-default-model` 等字段——装上 magpie 后，DSH 里可以直接切 DeepSeek/Kimi/
GLM/Claude 等任何已配置的模型。

## 构建与开发

```sh
go vet ./... && go test ./...   # 全套测试
make cli                        # 纯 CLI 版（无 cgo，交叉编译）
make build                      # 桌面版（需要 cgo + 系统 webview）
make dev                        # dev 模式：UI 热重载，网关用 3426 不与正式版冲突
```

## 总评

工程质量很高的 Go 项目：测试密度罕见地高、注释在讲「为什么」而不是「是什么」、
依赖极度克制。三个值得借鉴的点：多协议网关的 IR 翻译层、订阅凭据「借用不复制」
的设计、配置文件的最小化原子编辑。
