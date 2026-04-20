[English](Settings) | **中文**

# 设置

通过右上角的齿轮图标进入设置。两栏布局，分这几个 section：

- **常规（General）** — 语言、Beacon 显示器 / 快捷键 / 通知声音
- **LLM** — 云端和本地 provider，供 Blackboard + Risk Engine 使用
- **通道（Channels）** — Beacon（本地）和 Lark（远程）审批通道
- **Risk Engine** — 启用 AI 风险分析；切换省心模式
- **Persona** — 跨项目 AI 工具配置
- **Hooks** — Hook 安装状态 + 版本检查
- **关于** — 版本、作者、链接

## 常规（General）

- **语言** — English / 中文，立即生效。
- **Beacon 显示器** — 把 Beacon 固定到指定显示器（多屏用户必备，否则副屏可能错过通知）。
- **Beacon 快捷键** — 全局快捷键开关 Beacon 可见。
- **通知声音** — 14 个系统声音或静音；每项有预览按钮。

## LLM 提供商

配置 Blackboard AI 分析和 Risk Engine advisor 的 API 密钥。

### 支持的提供商

| 提供商 | 协议 | 默认模型 |
|---|---|---|
| Anthropic (Claude) | Anthropic | claude-haiku-4-5 |
| OpenAI | OpenAI | gpt-4o-mini |
| DeepSeek | OpenAI 兼容 | deepseek-chat |
| Groq | OpenAI 兼容 | llama-3.3-70b |
| DashScope（阿里巴巴）| OpenAI 兼容 | qwen-plus |
| Zhipu (GLM) | OpenAI 兼容 | glm-4-flash |
| Moonshot (Kimi) | OpenAI 兼容 | moonshot-v1-8k |
| MiniMax | OpenAI 兼容 | MiniMax-Text-01 |
| Volcengine（豆包）| OpenAI 兼容 | doubao-1-5-pro-32k |
| Ollama（本地）| OpenAI 兼容 | llama3.2 |
| 自定义 | OpenAI / Anthropic | 可配置 |

### 导入 / 导出

Memora 支持 SpeakOut JSON 格式批量导入/导出 API 密钥。

## 通道（Channels）

每个授权请求会 **并行 fan-out 给所有启用 channel**，first-response-wins，其他 channel 自动 dismiss。协议细节见 [Beacon](Beacon-zh)。

- **Beacon**（本地）— 始终可用，默认开启。
- **Lark（飞书）** — 通过飞书机器人远程审批。配置 bot token + 个人 open_id 或群 chat_id 作为接收人。人不在电脑前时用手机 approve 很方便。

## Risk Engine

- **启用** — 给灰色地带请求开 LLM advisor。advisor 返回 `level`（low/medium/high）、`recommendation`（allow/ask/deny）、动作动词、意图和关键参数。需要先在 LLM section 配好 provider。每个规范化命令缓存 5 分钟。15 秒超时；失败降级到静态规则，再失败降级到 raw command。
- **省心模式（Unattended Mode）** — 开启后，LLM 判 `level != high && rec != deny` 自动 approve 不打扰。Hard-deny 和 high-risk 仍弹通知。**默认关闭** —— 需明确 opt-in。LLM provider 离线时自动降级回正常模式（兜底保护）。

⚠️ *历史说明*：v0.3 用的是 `auto_allow_low_risk` key。v0.4 已移除，旧版开了 auto-allow 的用户升级后会默认进入正常模式，要恢复自动放过需手动开省心模式。

## Persona (L1)

查看来自你的 AI 工具的跨项目配置文件：
- Claude Code：`~/.claude/CLAUDE.md`、`~/.claude/settings.json`
- Codex：`~/.codex/AGENTS.md`、配置
- Cursor：`~/.cursorrules`

## Hooks

显示已安装的 `memora-hook` 版本 vs 期望版本（冻结在 `.app` 里）。版本不一致时显示琥珀色警告 banner + 重装说明。重装按钮把 hook 配置写到活跃 AI 工具的 settings，并把签好名的 hook 二进制 copy 到 `~/.memora/bin/memora-hook`。

## 关于

版本信息、作者、项目主页和许可证链接。
