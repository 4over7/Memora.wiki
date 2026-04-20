**English** | [中文](Settings-zh)

# Settings

Access Settings via the gear icon in the top-right corner. The panel has a two-pane layout with these sections:

- **General** — Language, Beacon display / hotkey / notification sound
- **LLM** — Cloud and local providers for Blackboard + Risk Engine
- **Channels** — Beacon (local) and Lark (remote) approval channels
- **Risk Engine** — Enable AI risk analysis; toggle Unattended Mode
- **Personas** — Cross-project AI tool configs
- **Hooks** — Hook installer status and version check
- **About** — Version, author, links

## General

- **Language** — English / 中文. Applied immediately.
- **Beacon display** — Pin Beacon to a specific monitor (critical for multi-monitor setups where a secondary screen might otherwise miss notifications).
- **Beacon hotkey** — Global shortcut to toggle Beacon visibility.
- **Notification sound** — 14 system sounds or None. Each has a preview button.

## LLM Providers

Configure API keys for Blackboard's AI analysis and Risk Engine's advisor.

### Supported Providers

| Provider | Protocol | Default Model |
|---|---|---|
| Anthropic (Claude) | Anthropic | claude-haiku-4-5 |
| OpenAI | OpenAI | gpt-4o-mini |
| DeepSeek | OpenAI-compat | deepseek-chat |
| Groq | OpenAI-compat | llama-3.3-70b |
| DashScope (Alibaba) | OpenAI-compat | qwen-plus |
| Zhipu (GLM) | OpenAI-compat | glm-4-flash |
| Moonshot (Kimi) | OpenAI-compat | moonshot-v1-8k |
| MiniMax | OpenAI-compat | MiniMax-Text-01 |
| Volcengine (Doubao) | OpenAI-compat | doubao-1-5-pro-32k |
| Ollama (Local) | OpenAI-compat | llama3.2 |
| Custom | OpenAI / Anthropic | configurable |

### Import / Export

Memora supports SpeakOut JSON format for bulk import/export of API keys.

## Channels

Each approval request is dispatched to **all enabled channels** in parallel — first response wins, others auto-dismiss. See [Beacon](Beacon) for protocol details.

- **Beacon** (local) — Always available. On by default.
- **Lark (飞书)** — Remote approvals via Lark bot. Configure bot token + personal open_id / chat_id as the receiver. Useful when you're away from the machine and want to approve from mobile.

## Risk Engine

- **Enabled** — Turns on the LLM advisor for gray-area requests. Advisor returns `level` (low/medium/high), `recommendation` (allow/ask/deny), action verb, intent, and key parameters. Requires an LLM provider configured above. Responses cached 5 minutes per normalized command. 15-second timeout; on failure, falls back to static rules then raw command.
- **Unattended Mode** (省心模式) — When on, LLM-judged `level != high && rec != deny` is auto-approved silently. Hard-deny and high-risk still prompt. **Off by default** — opt in with awareness of the tradeoff. Falls back to Normal Mode when the LLM provider is offline (safety net).

⚠️ *Historical note*: v0.3 used `auto_allow_low_risk`. This key was removed in v0.4; users upgrading with auto-allow previously on land in Normal Mode by default and must explicitly enable Unattended Mode.

## Personas (L1)

View cross-project configuration files from your AI tools:
- Claude Code: `~/.claude/CLAUDE.md`, `~/.claude/settings.json`
- Codex: `~/.codex/AGENTS.md`, config
- Cursor: `~/.cursorrules`

## Hooks

Displays installed `memora-hook` version vs expected (bundled in the `.app`). An amber banner + reinstall instructions appear on mismatch. Reinstall button writes hook config to the active AI tool's settings and copies the signed hook binary to `~/.memora/bin/memora-hook`.

## About

Version info, author, project page, and license links.
