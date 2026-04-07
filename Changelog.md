# Changelog

## [0.3.0] — 2026-04-07

### Added — Beacon V3
- **File-based authorization IPC**: Hook polls `~/.memora/beacon-responses/<toolUseId>.json` for up to 30s, then falls back to terminal prompt. Replaces fragile keystroke simulation entirely — works across macOS Spaces, multi-window terminals, and any focus state.
- **AXDocument-based project detection**: Reads `kAXDocumentAttribute` (OSC 7 cwd) directly from focused window. No reliance on window titles. Works for Ghostty/Terminal/iTerm2/Warp out of the box.
- **Preferred display setting**: Pin Beacon (project info + notifications) to a specific monitor. Critical for multi-monitor setups (e.g., vertical secondary screen) where notifications would otherwise be missed.
- **Per-request resolved tracking**: PostToolUse writes `toolUseId` (not timestamp) → precise notification dismissal even with rapid queue.
- **Notification queue**: Multiple PreToolUse requests now display sequentially.

### Fixed
- UI not updating on rapid project switches (`transitionTo` early-return left stale data on screen). Now `beacon:show` always re-renders contentView.
- Notification panel clipping on non-notch external displays (panel height was `210 + notchH` but content used `max(notchH, 32)` as top padding).
- Hook timeout left orphan UI — hook now deletes request file on timeout so Dart auto-dismisses.
- Stale response file accumulation in `~/.memora/beacon-responses/` (cleaned on startup).
- `flutter build macos` produces ad-hoc signed builds → use `build.sh` for proper Developer ID signing.

### Removed
- All keystroke simulation code (`sendKeystrokeToTerminal`, `findAndRaiseTerminalWindow`, `raiseWindowContaining`, `sendKeyCodeToPid`, `keystrokeForAction`) — ~100 lines of fragile AX/CGEvent code replaced by file-based IPC.

## [0.2.22] — 2026-04-06

### Added — Beacon (Dynamic Island for AI Coding)
- Floating panel above menu bar with pixel crab mascot
- Authorization dual-channel: Allow/Deny alongside terminal prompt
- Keystroke forwarding via `CGEvent.postToPid()` — no focus switch
- Configurable permission rules per source+tool
- Concave arc shape — panel "grows from screen edge"
- Context-aware state machine (collapsed/expanded/notification)
- Click expanded → open project in Memora

### Added — Core
- **Continue V2**: Cross-tool workspace creation — git clone + MEMORA_CONTEXT.md with full conversation history, git log, and project files
- **Drift Awareness**: Plan vs actual work comparison panel in Blackboard, with user verdict buttons (OK / Circle back / Adopt)
- **Context-Linked Commits**: Hook detects commits during AI sessions and links them to conversations; linked commits show 💬 icon
- **Onboarding tour**: 6-step interactive guide with spotlight overlay, replayable via ? button
- **i18n**: English + Chinese language support, switchable in Settings
- **Auto git protection**: ~/.memora/ data auto-committed on every sync
- Settings: "Reinstall Hooks" button for retry after skip/failure

### Improved
- Blackboard view toggle: Insights | vs Plan
- Prev/next commit navigation buttons
- Search: keyword highlighting, snippet around match, result count
- Session timeline: right-click commits for Recall/Branch
- Branch dialog: Browse button for target directory in Clone mode
- Drift reads strategy files full text; continue context expanded to 50 commits + 10 sessions
- Responsive Blackboard cards, fullSizeContentView titlebar

### Fixed
- Notification auto-dismiss race condition
- Stale request file cleanup on startup
- AXObserver for instant window switch detection
- Commit-link processing moved after git sync (prevents silent association loss)
- Drift verdict cancellation now persists to DB
- Branch filter shows empty state instead of silent fallback
- Excluded *.db from git protection (was causing disk bloat)
- flutter analyze 0 issues, flutter test 52/52 pass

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
