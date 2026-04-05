# Changelog

## [0.2.22] — 2026-04-06

### Added — Beacon (Dynamic Island for AI Coding)
- Floating panel above menu bar with pixel crab mascot
- Authorization dual-channel: Allow/Deny alongside terminal prompt
- Keystroke forwarding via `CGEvent.postToPid()` — no focus switch
- Configurable permission rules per source+tool
- Concave arc shape — panel "grows from screen edge"
- Context-aware state machine (collapsed/expanded/notification)
- Click expanded → open project in Memora

### Fixed
- Notification auto-dismiss race condition
- Stale request file cleanup on startup
- AXObserver for instant window switch detection

## [0.1.5] — 2026-04-01

### Added
- **Continue V2**: Cross-tool workspace creation — git clone + MEMORA_CONTEXT.md with full conversation history, git log, and project files
- **Drift Awareness**: Plan vs actual work comparison panel in Blackboard, with user verdict buttons (OK / Circle back / Adopt)
- **Context-Linked Commits**: Hook detects commits during AI sessions and links them to conversations; linked commits show 💬 icon
- **Onboarding tour**: 6-step interactive guide with spotlight overlay, replayable via ? button
- **i18n**: English + Chinese language support, switchable in Settings
- **Scrollbar commit markers**: Orange minimap showing git commit positions
- **Auto git protection**: ~/.memora/ data auto-committed on every sync
- **Pretty DMG installer**: Drag-to-Applications layout

### Fixed
- Scrollbar markers use estimated pixel heights for accurate positioning
- Version display shows full git hash
- Clone mode has Browse button for folder picker
- Context menu items have subtitle descriptions
- Excluded *.db from git protection (was causing disk bloat)

## [0.1.2] — 2026-03-31

### Added
- Dual-track timeline (conversations + git commits)
- Blackboard (AI-powered project analysis)
- History Branching (Worktree and Clone modes)
- Message-level Continue (export as Markdown)
- Six-layer knowledge model (L1-L6)
- Multi-provider LLM support (12+ providers)
- Full-text search across conversations and commits
- Code signing + DMG packaging

## [0.1.0] — 2026-03-29

### Added
- Initial release
- Flutter + Rust architecture
- Hook-driven conversation capture
- Claude Code, Codex, OpenCode, Cursor support
