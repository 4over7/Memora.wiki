# Changelog


## [1.2.5] — 2026-09-12

- 🖥️ **A stable default display for notifications**: “Auto (main display)” is now the default when no display preference has been saved. “Auto (follow mouse)” remains available as a separate option, and a specific display can still be selected.
- 🎯 **The real macOS primary display**: routing now follows the display that owns the menu bar, rather than the screen containing the focused window. The star shown in Settings uses the same rule as the actual Beacon route.
- 🛟 **Practical fallback behavior**: if the primary display is obscured by full-screen content, Beacon falls back to the display containing the pointer. Existing saved display preferences are preserved across the upgrade.

## [1.2.4] — 2026-08-20

- 🚨 **Audit only (allow everything)**: a deliberately red, high-risk bypass outside the four risk-engine modes. Ordinary approval requests execute immediately without waiting for AI analysis, Beacon, or Lark, while the redacted request and an `audit-only` decision are still recorded. Enabling it requires the full confirmation phrase and offers Session, 1 hour, or Permanent duration; the one-hour deadline does not extend across sleep.
- 🛡 **One final self-protection gate**: Memora data, audit files, approval configuration, hooks, and the installed app still require a human decision and cannot be re-approved by hard-allow or full-auto. Coverage includes Edit, Write, NotebookEdit, multi-file Codex patches, shell redirects, relative paths, and common cp / rg / Git / SQLite variants. This mode is for users who knowingly want execution plus an audit trail; **it is not a safer auto-approval mode**.
- 🧠 **Deduplicated Continue context**: when a project has both `CLAUDE.md` and an `AGENTS.md` symlink pointing to it, the same project instructions are no longer inserted twice. Separate files that merely share identical content remain intact.
- 📦 **Release package**: the locally installed app is now stapled after notarization too, matching the app distributed inside the DMG and avoiding an online notarization lookup on first offline launch.

## [1.2.3] — 2026-08-18

> The previous release audited the two main pipelines. This one went through the remaining ten modules one at a time — data layer, UI, notification channels, Beacon, hook, bridge layer, ops scripts, OpenCode plugin. Each module ran "review → fix → review again" until a full review found nothing at P2 or above.
>
> Almost everything fixed here was **an error that never reported itself**: timestamps silently becoming 1970, session durations short by 5 days, file history permanently empty for monorepo subdirectories, Workspace reporting success while leaving you a directory with no code. This class of problem looks fine in the UI and leaves clean logs — you only see it by cross-checking fields against each other. So this release also ships two health-check scripts.

- 🕐 **Timestamps and session duration**: Cursor messages all carried `1970-01-01` (23 of them locally). The fallback for a missing value never fired on that path — a missing field reads as `0`, and `0` is a *valid* instant (the 1970 one), not "no value". Those messages sorted ahead of everything on the timeline, and Continue assembled context in the wrong order. Separately, **session end times were being overwritten by older records** (2 sessions locally, the worst short by 133 hours): when Claude Code resumes, one session is stitched from several transcripts, and the processing order isn't fixed — an older fragment arriving last would write its end time back over the newer one. Both are **corrected in place on startup**; no content is deleted.
- 📁 **Monorepo subdirectories**: projects like `MerchantAI/cli`, `server`, `chat` that have no `.git` of their own (8 of 40 projects locally) had **permanently empty file history** — the "is this inside a git repo" test only looked for a `.git` directory, so subdirectories returned empty immediately. Their **commit ordering was also wrong** in Continue and Workspace: git timestamps carry the author's local timezone, so sorting them as strings isn't sorting them by time — 3,344 of 6,865 local commits land in a different position, and at the "most recent 20/50" cutoff you'd lose genuinely newer commits.
- ⚠️ **Workspace no longer pretends to succeed** (behavior change): creating a Workspace from a directory that **isn't a git repository root** used to create an empty directory, write the context file, and return "created" — and you'd find no code inside. It now fails with a clear error asking for the repository root. This applies to both monorepo subdirectories and directories genuinely not under git.
- 🔗 **Commit-to-session links**: a link is now written only after confirming the session actually exists. Without that check, links could point at sessions that were never there (1 locally) — the UI showed "linked to a session" and clicking through found nothing. **Leaving it blank files the commit honestly under "other commits"; a fake link makes you believe it's retrievable.** Existing links of this kind are cleared on startup — the link only, never the commit record.
- 🧹 **The other nine modules**: the UI layer now discards stale async results (switching projects or pages no longer lets an in-flight older result overwrite a newer one); notification channels decide "who responded first" by when the receipt hits disk; Beacon's request queue stays consistent with native window state; the hook tightened its approval protocol and commit watermark; the bridge layer no longer disguises failures as empty lists or `false`; ops scripts no longer report "clean" when a check was incomplete; OpenCode now reads its own database as the source of truth and records all four token categories.
- 🩺 **Two health-check scripts** (`ingest` and `core`): read-only, run against a consistent database snapshot, and don't contend with the running app. They found the issues above on their first run. This pipeline has had four incidents historically — duplicated messages, an index that grew until the disk filled, timestamps inflated 1000× — and every one of them was investigated only *after* something looked wrong. Now it can be checked proactively.

## [1.2.2] — 2026-08-16

> The result of a whole-repo audit across twenty-one cross-review rounds. Security fixes dominate — including one where **the default mode was deciding on your behalf** under a specific configuration. Every change to the decision layer did two things: revert the fix and confirm a test goes red (~60 of them), and measure the net change in allow-direction across 7,311 real commands.

- 🚨 **The default mode was deciding for you** (upgrade first): with the risk engine on "AI advises, you decide" (the default) *and* Lark managed mode enabled, low-risk commands were auto-approved outright. You chose "I decide"; the system decided. The cause: one criterion relied on two call sites each remembering it — the local path checked the mode, the managed path didn't. Now it lives in a single entry point. Two consistency gates were added alongside (no auto-approve when the AI says "destructive" yet also "low risk, allow"; none below 0.7 confidence) — **both cost zero extra prompts**: across 4,709 real verdicts the first never occurred and the lowest confidence was 0.8.
- 🔐 **Execution entry points inside the read-only allowlist**: the silent-allow layer matched command names without looking at what they can do. `rg --pre=<program>` / `ag --pager <program>` execute an arbitrary program; `!` in `less '+!<shell cmd>'` is a shell escape, and **`more` on macOS *is* less**; `uniq <in> <out>` treats the second **positional argument** as an output file and overwrites it; `env PATH=<dir I control> cat f` matches the allowlist while running a different binary entirely; plus `file -C` / `diff -l` / `nm --plugin` / `less -o`. This class is unbounded by construction, so the approach changed: **all 61 members swept once against their man pages**, rather than two or three per round. `ll` / `where` were removed outright — on macOS they're usually aliases or third-party programs. Notably there is **no** blanket `-o` rule: `hexdump -o` / `ps -o` / `nm -o` are display formats, not output files.
- 🛡 **Fast paths that skipped the decision chain**: SSH (inner commands were name-matched only; the `sudo` branch runs as root on the remote host, and remote write redirects went unchecked — containment is computed against the **local** directory), the `command` / `env` / `xargs` / `pnpm exec` wrappers, and trusted scripts (which returned before parsing, with a "single command" test that didn't treat newlines as separators). `xargs` ended up conservative: it appends each stdin item to the argument list, so "no dangerous option in the static arguments" cannot prove there is none at execution time.
- 🐚 **Shell parsing semantics** (each verified against real bash): `>&<file>` in bash sends both stdout and stderr to that file, but the parser recorded it as `&<file>` — not starting with `/`, so it passed as a project-relative path; redirect targets were truncated at quotes or escaped spaces (`> "/a b"` yielded just `/a`) while containment ran on that truncated prefix; a line continuation only counts with an **odd** number of backslashes, and the shell deletes it rather than replacing it with a space; `$(( ))` is arithmetic expansion, not command substitution (previously `echo $((1 + 2))` parsed out a command named `1`, prompting you for nothing).
- 🧠 **Evidence handed to the AI**: gray-zone decisions now check the disk first, giving the model **measured facts** — does the file exist, is it tracked by git, does it have uncommitted changes — instead of leaving it to guess from the command text. Three hard rules: say "unknown" when a check fails (the working-tree-dirty bit used to default to "clean", and nothing ever sent that field); **never fabricate facts** (matching on "the argument contains a slash" turned sed scripts, regexes, and command-substitution closing parens into paths — 608 of 992 facts came from that; now 143, all genuinely paths); and collection must never become an execution entry point or slow approval down (measured at 18ms). The content is partitioned too: system-measured facts are kept separate from agent-controlled input.
- 🗂 **Three tools were never actually collecting**: Cursor (conversations had moved to a different table), Antigravity (knowledge items were silently dropped for lacking a project path, while the pipeline reported success), OpenCode (no tool calls stored at all). All failed quietly — no errors, no logs, indistinguishable from "you never used it".
- 📋 **Auto-allowed decisions finally reach the audit trail**: the commands Memora approves for you — precisely the ones you don't see — were entirely absent from approval history. 86% of 97,480 local verdicts had no matching decision. Source attribution was fixed too (Codex verdicts were all recorded as Claude Code).
- ⚡ **Fewer interruptions**: replaying sixty thousand real commands shows roughly **15,000 fewer prompts** — the largest class being `2>/dev/null` treated as a write outside the project.

## [1.2.1] — 2026-08-13

> Making the approval-gateway promise auditable: can the gateway fail silently, can you see the whole command, can you find out afterwards what you approved.

- 🔒 **The gateway can no longer fail silently**: the hook can still be listed in your config while no longer intercepting anything — the binary deleted, `settings.json` rewritten by another tool, Codex's feature switch turned off. The UI looked fine while every command ran unreviewed. Memora now checks at startup and on every sync cycle (60s), and shows a banner when it is broken. The check was also tightened from "the string memora-hook appears in the config" to "we can prove it intercepts" — `memora-hook --version` satisfied the old shape while approving nothing.
- 🔒 **"Never installed" and "installed then broke" are now told apart**: a tool you never set up is no longer reported as a fault, and a gateway that was already broken at upgrade time — the case that most needs the warning — is no longer permanently silenced. Uninstalling via `memora-hook uninstall` leaves a marker, so the banner goes away.
- 👁 **Commands no longer lose their tail**: Beacon and the approval center used to truncate the end, and the end is exactly where an appended destructive suffix lives (`… && rm -rf ~/`). Measured against ~29,000 real commands on this machine: median around 300 characters, **65% exceed the visible area**. The middle is now elided instead, with both ends kept and "N characters omitted" stated; the approval center shows the full command, scrollable and selectable.
- 👁 **The Allow All button is gone**: the hook protocol has no notion of a persistent grant, so that button collapsed to a plain allow and produced no rule — while implying "from now on". The real persistent grant is **Allow Forever**, which goes through Memora's own authorization memory (you confirm the pattern in the Agent tab before it becomes a rule). Keeping the rule in Memora rather than writing it into Claude Code's permission list means every auto-approval is still recorded, auditable and revocable.
- 📋 **Two thirds of approval history showed no command**: the readable form of the command lives in one field and history read only the other, displaying `{}` when it found nothing — you knew you had approved something, but not what. Fixed; measured 66% → 0%. The per-record command limit also went from 500 to 2000 characters, raising full retention from 66% to 96%.
- 🐛 Receipt paths are no longer built from the host-supplied ID (an ID containing `../` could write a receipt outside `~/.memora/`); the "one decision per request" guard now holds across processes and restarts, so a restart no longer re-shows an already-answered request or lets a second decision overwrite the first; all three decision entry points (Beacon / Lark / approval center) share one guard and verify the request is still pending before writing.
- 🐛 A late "allow" arriving after a Codex timeout is no longer turned into a denial; install/uninstall now write config files atomically, preserving permissions and symlinks; branching from a historical Continue checkpoint no longer pulls in messages and commits from after that point; monorepo subdirectory projects can see their own commits and commit counts.

## [1.2.0] — 2026-08-11

> Approvals now ask "are you here?", not just "should I ask?". Sync got 4× faster.

- 🆕 **Presence-aware approvals (dual-live channel)**: a request that needs your call pops on Beacon first; only if nobody answers it locally within the grace period (45s by default) does it get mirrored to Lark. Requests you approve at your desk never reach your phone — no spam, no wasted Lark quota. After the card is sent, Beacon and Lark are both live; whichever you answer first wins. Configurable under Settings → Notification Channels → Lark (None / 15s / 45s / 2min).
- 🆕 **Flag a misjudgement after the fact**: Approval center → History → click any row; the detail dialog now offers "Shouldn't have asked" / "Should have blocked". Flags go to the Agent tab, where you confirm the pattern before it becomes a rule.
- ⚠️ **Behaviour change: deny-list hits are no longer auto-denied** — they are handed to you like any other call needing judgement (defaulting toward deny). The class that most deserves a human decision shouldn't be the only one you never see. If the wait times out, Claude Code hands the call back to the terminal for confirmation and Codex denies it — nothing slips through.
- ⚡ **Sync time 3.4–4.5s → 0.9s**: commit linking no longer re-reads the whole event log every cycle (2s → 1ms); a set of transcripts was being re-parsed every cycle because the incremental watermark was keyed on the wrong thing (163 MB → 0); the event log is now split by day, so snapshots stop rewriting the whole file for a few KB of new lines.
- 🐛 **Inflated token stats**: messages replayed into a transcript during compaction had their usage counted twice — one local session read 34.7M against a real 22.1M (+57%).
- 🐛 A batch of approval timing bugs: two writers overwriting the same verdict, a reply quoting a stale Lark card being applied to an unrelated request, already-executed commands popping up again for approval, and decisions being dropped after the Lark channel was toggled off and on.
- 🔒 **Credentials in URLs no longer leak**: `https://user:password@host` was not redacted, so it reached the LLM provider along with the command, and was stored in local feedback and rule files.
- 🌍 About 150 Chinese-only strings (project grouping, trusted scripts, Agent tab …) are now bilingual.

## [1.1.5] — 2026-07-21

> Search and approval-history improvements, plus two rounds of security, credential and data-integrity hardening.

- 🆕 **Full command view in approval history**: click any row for the complete command / arguments (pretty-printed JSON, scrollable, selectable), metadata, and one-click copy.
- 🆕 **History shows which agent initiated** (Claude Code / Codex), taken from the event stream's `source` field rather than the tool name.
- 🆕 **Search result sorting**: by relevance, newest or oldest.
- 🔒 **LLM API keys move to the macOS Keychain** instead of plaintext preferences; existing plaintext fields migrate automatically.
- 🔒 **Hard-allow tightened for sensitive reads**: reading a real `.env`, SSH / cloud credentials, private keys, the full environment or Keychain passwords is no longer silently allowed; templates like `.env.example` still are.
- 🐛 SQLite errors no longer masquerade as empty data; compacted archives are no longer re-ingested; the session-id chip copies again on click.

## [1.1.4] — 2026-06-22

> Follow-up hardening for the v1.1.3 data-protection slimming.

- 🐛 **Slimmer data-protection snapshot**: `.gitignore` now also excludes regenerable dev samples / eval data (tool-use-samples / risk-annotated-bash / deepseek-eval-results) and beacon runtime cache; existing repos auto-converge on the next sync. Core data (events, session summaries, feedback, rules) stays protected.
- 🐛 **Clock-rollback robustness**: a backward system-clock jump no longer wrongly stalls auto-save.
- 🛠 Rebuild/slimming script hardened (running-app detection, Ctrl-C rollback, backup collision guard); fixed an occasional x86_64 packaging `pub.dev` socket error.

---

## [1.1.3] — 2026-06-22

> Data-protection repo slimming: `~/.memora/.git` shrunk from 10GB+ to 12MB per machine.

- 🐛 **`~/.memora/.git` runaway-bloat fixed**: the self-managed git snapshot repo used to do a full `git add -A` every minute, never gc, and only excluded the database — so raw conversation copies (~2GB), the event stream, and logs were re-snapshotted forever, pushing `.git` past 10GB (~+400MB/day).
  - Commit cadence cut from every minute to hourly; `git gc` runs after each commit.
  - `.gitignore` now excludes `raw/`, all `*.log`, and backup dirs; existing repos auto-converge on the next sync.
  - Bundled one-shot slimming script; core data (events, session summaries, rules, feedback) stays protected and the working database is untouched.

> 📦 Available for both Apple Silicon (aarch64) and Intel (x86_64).

---

## [1.1.2] — 2026-06-14

> Lark API usage optimization + auto-update security / robustness hardening.

- 🔒 **Lark managed-mode API usage cut sharply**: approval polling now backs off by card age + auto-cleans stale cards, so long-pending cards no longer keep burning the Lark API quota.
- 🔒 **Auto-update hardening**: verifies official release identity + blocks version-replay downgrade before installing; download timeout + size cap; install failures are now visible and recoverable.
- 🐛 Better handling / feedback for "no matching package for this arch / stalled download / interrupted install".

---

## [1.1.1] — 2026-06-13

> Fixes and polish after the v1.1.0 design release.

- ✨ **Manual theme mode**: Settings → General → Theme — choose System / Light / Dark, remembered across launches.
- 🗂️ **Ephemeral sessions unified**: one-off review / worktree conversations no longer pile up as empty placeholder projects; they're collected into a single "Ephemeral" project so the list stays clean. Also fixes an occasional "path overlap" false warning on merge suggestions.
- 🔒 **Auto-update hardening**: verifies the official release identity (signature + notarization) before installing.
- 🐛 **Merge routing fixes**: after merging sub-projects, "continue" / "branch" / "open commit" now use the correct member repo; plus path escaping.

---

## [1.1.0] — 2026-06-12

> **New design language "Amber in Obsidian" + Light mode.** Reworked from the placeholder purple into an "archival amber × obsidian" time-machine UI; the home screen is rebuilt as a "stable stream" timeline; adds a light / dark dual mode that follows the macOS system appearance.

- 🎨 **New design language**: primary archival amber `#D6A24A` (sealed time = the only "light") + layered obsidian neutrals + warm-white text; SF Pro + SF Mono; hairlines + amber glow (restrained shadows). Established a semantic token system.
- 🌓 **Light / Dark dual mode**: new "warm paper" light mode, follows the macOS system appearance automatically.
- 🗂️ **Information architecture rework**: Approval Center promoted to top-level nav (was buried 4 levels deep); sidebar split into "Global / Projects".
- 📜 **Stable stream timeline** (home rebuild): sessions anchored by start time, grouped by day (never reorder); recording / duration / parallel tags; commits nested under their conversation (Context-Linked); session detail drops the split view; floating "back to top".
- 🧠 **Blackboard slim header**: "Project now" slimmed to a collapsible bar, showing "unlanded ideas" by default.

---

## [1.0.2] — 2026-06-11

> Dashboard model distribution follows the global metric + unified token basis + model distribution added to the share card; **fixes a Cursor message-duplication data bug** (same root cause as v1.0.1's Codex, affects Cursor users).

- 🔥 **Cursor message duplication fix**: Cursor used a random UUID as the message id; re-ingesting on source update (`lastUpdatedAt`) kept inserting duplicates. Changed to a deterministic `cursor-<composer>-<bubble_id>`; upgrading auto-cleans and fully rebuilds.
- 🆕 Model distribution now follows the top metric switcher (dialogues / messages / tokens); the share card gained the model-distribution panel too.
- 🆕 Model-distribution tokens unified to **billed, prorated per model** (consistent with the core numbers / tool distribution), annotated with "without cache X" (actual output) — reveals which models have heavy cache re-reads.

---

## [1.0.1] — 2026-06-11

> **Fixes a serious Codex message-duplication data bug** (~5x inflation measured) — every Codex user's session / message / token stats were affected; upgrading auto-cleans and backfills.

- 🔥 Codex used a random UUID as the message id with incremental ingest; every growth of an active session re-ingested and piled up duplicates (28507 vs the true 4862). Changed to a deterministic `codex-<session>-<seq>`; upgrading auto-cleans + rebuilds FTS + backfills per-message tokens.
- 🆕 Model distribution follows the global metric switcher (dialogues / messages / commits / tokens).

---

## [1.0.0] — 2026-06-11

> **First 1.0 milestone**: Beacon Approval Center + unified wait timeout as a global setting + a round of deep approval-security hardening.

- 🆕 **Beacon Approval Center**: approvals upgraded from a "transient single card" to a "persistent queue + history + search + orphan cleanup". Missed cards can still be handled; requests whose source session has exited are auto-flagged and cleaned.
- 🆕 **Unified wait timeout**: removed Beacon's hardcoded 30s; it now shares the global "wait timeout" with Lark managed mode (5min / 30min / 2h / 24h, default 30min).
- 🔒 **Security hardening**: cross-review B1-B7 + 6 independent Codex review rounds, plugging ~48 hard-allow bypasses / edge variants + IPC data loss + Rust data-integrity defects.

---

## [0.9.4] — 2026-06-09

> **Major auto-save data-protection fix** (a bug that silently failed for 2 months) + multiple Beacon / Risk / Dashboard / project-grouping fixes.

- 🔥 Three-layer auto-save fix: orphan-lock self-healing + mutex-serialized git section + tightened gitignore (local cleanup 25G→2.7G, .git 6.2G→743M).
- 🐛 Beacon commit count capped at 999 fix / Risk `.env` false positive / Dashboard per-day split across days / project-grouping display_path.

---

## [0.9.3] — 2026-05-24

> **Four Dashboard enhancements** (inspired by Claude / Codex monitoring tools) + **Codex model-parsing fix**.

---

## [0.9.2] — 2026-05-22

> **Patch release**: 3 UI bug fixes after v0.9.1 dogfooding.

---

## [0.9.1] — 2026-05-22

> **Maintenance release**: dual-arch packaging infrastructure (aarch64 + x86_64, fixes Intel users downloading the wrong build) + root-cause fixes for 3 classes of data issues + session-detail copy fix + industry-standard version management. No new features, but a major release-infrastructure overhaul.

---

## [0.9.0] — 2026-05-21

> 📊 **Two major features + 9 days of dogfood-driven hardening**. Covers 444 commits since v0.8.0.
> New: **Project Grouping** (solves monorepo subdirs + parallel-clone scatter) + **Dashboard & Share Card** (see your AI Coding at a glance + one-click game-save-style share image for promotion).
> Hardening: User Feedback Loop (Phase A-E) + Risk Engine shell-aware lexer rewrite + 11 classes of false-positive fixes + Codex review rounds 3-8.

---

### 🆕 Project Grouping — canonical project + membership two-layer model

Solves two real scenarios:
- **MerchantAI monorepo** — 8+ subdirs were scattered across N independent projects
- **LingoBuddy 4 parallel experimental clones** (from the same origin) were also split

Session data has zero migration cost; merging is fully reversible.

- **Data model**: new `project_groups` + `project_membership` + `project_suggestions` tables. The original `projects` table is preserved as cwd-level membership — sessions/commits FK references are untouched
- **Sidebar right-click menu**: Rename / Merge into… / Split out / Set sub-label. Merge dialog lists existing groups + "+ Create new project"
- **Multi-member detail aggregation**: sessions / commits / Blackboard LLM context / file tree all aggregate across all members (previously single cwd). Each session row shows a source chip (sub_label or project name)
- **SuggestionEngine auto-recommend**: on every sync, scan each cwd's `.git/config` for `remote.origin.url` (ssh/https/.git-suffix normalized), group by remote and emit pending suggestions. Rule 2: same root + same remote (monorepo) / Rule 3: different roots + same remote (clone copies). Banner UI in sidebar top, three buttons: Merge / Details / Dismiss

### 🆕 Dashboard panel + Share Card

📊 Dashboard entry added to the left nav (above Agent). One-click AI Coding panorama.

- **5 core stat cards**: Projects / Dialogues / Messages / Commits / Tokens (API-billed total, includes cache_read)
- **🔥 Streak**: consecutive AI Coding days + longest streak. Algorithm: any day with a session or commit counts; a gap resets
- **Time-series bar chart** / **AI tool distribution** / **24h × 7day activity heatmap** / **Top 5 project ranking** / **Action stats** (11 event types)
- **Global metric switch chip**: Dialogues / Messages / Commits / Tokens — all components rerender in sync. Zero reload (backend pre-aggregates 4 dimensions)
- **Time window switch**: 7d / 30d / 90d / All

**Share Card**: top-right [Share] button → split-pane dialog
- Left: 8 section checkboxes (Core / Streak / Trend / Tools / Heatmap / Top projects / Actions / Custom text) + 5 Core sub-toggles (Projects/Dialogues/Messages/Commits/Tokens independently selectable) + custom text 100-char limit
- Right: 800px live preview
- **Project names are forcefully anonymized** (dashboard shows real names; share image always A/B/C/D/E)
- Always includes branded footer: Memora 忆码 logo + GitHub QR (`github.com/4over7/Memora`) + tagline "Checkpoint your AI coding"
- `RepaintBoundary.toImage(pixelRatio: 3.0)` for hi-DPI PNG, `FilePicker.saveFile` lets users choose location
- Full i18n via `S.locale` (Chinese / English)

### 🆕 User Feedback Loop (root cause over patches)

Replaces the unsustainable "developer manually patches every false positive" model. Phases A-E all shipped.

- **Beacon Allow forever / Deny forever buttons**: extra decision row + writes to FeedbackStore
- **LLM-assisted PatternExtractor**: feeds command sample + Memora verdict + user choice to LLM, generates trust pattern / deny rule candidates
- **RulesStore unified data layer**: `~/.memora/rules.json` schema with source tags (builtin / user / feedback); startup migrates legacy `trusted-scripts.json`
- **Agent tab UI** (main nav entry): pending feedback list + editable pattern + [LLM optimize] button + [Confirm → write rules]; effective rules list + delete. **LLM is always advisor, user is decider** (key product decision)
- Safety red line: built-in deny-list (`rm -rf` / `push --force` etc.) can never be overridden by user feedback

### 🆕 Risk Engine major tightening (since v0.8.0)

- **Shell-aware lexer**: switched from string scanning to AST, correctly handles quotes / heredoc / command substitution / subshells / redirects. Fixes a batch of literal-keyword false positives
- **hard_allow.dart** extracted as standalone module + 59 unit tests
- **A-fix deny-list grace timer**: explicit deny response on hit + 25s grace window, prevents hook-timeout silent pass-through (previously was a security hole for `rm -rf`)
- **F11 v2 trust-script command mode**: patterns with spaces match full command with args via glob; `~` path expansion supported
- **C-fix multi-segment commands**: all segments must be safe before hard-allow
- **#23 SSH remote sudo+readonly+non-secret path hard-allow** / **#27 _stripShellRedirect strips subshell parens** / **#28 lark-cli pipeline trust**
- **#26 `/tmp` Write hard-allow** + macOS TMPDIR `/var/folders`
- Codex review rounds 3-8: user-deny glob anchored to cmd boundary / shell wrapper path stripped (incl. absolute `/bin/bash`) / bash `-c` boundary / heredoc unquoted body containing `$()` marked unsafe / npm/cargo publish FP

### Fixed

- **FTS5 search hyphenated-keyword error** (searching `sing-box-for-apple` returned 0; FTS5 treated `-` as NOT/column operator) — fixed by phrase-wrapping every token
- **Multi-member sessions sort by endedAt** (long sessions started early but still active by night were being sorted to middle); now matches Rust SQL `ORDER BY COALESCE(ended_at, started_at) DESC`
- **Tool distribution percentage 1491% bug**: `clamp(1, 1 << 30)` capped total at 1.07B but 16B tokens divided by wrong denominator → batch `1 << 30` → `1 << 62`
- **Share card export ENTITLEMENT_REQUIRED_WRITE**: build.sh codesign was missing `--entitlements`; added `--entitlements macos/Runner/Release.entitlements` + plist `user-selected.read-write`
- **Streak badge centered** + **bar chart width=0 fix** (Column crossAxis=start doesn't stretch children; explicit SizedBox(width) + CustomPaint(size))
- **Beacon Allow forever security inversion bug (Codex round-1 critical)**: `denyForever` was being treated as allow at hook level but audit log wrote "deny" — normalize action fix
- **rules.json write is now atomic** (previously trust list could silently disappear after crash)
- **`commandSample` redaction**: filters secrets (API keys / tokens) before writing to feedback.jsonl + sending to LLM
- **events.jsonl now carries feedbackLabel** + **setCachedForTesting goes through RulesStore** + **replaceTrustPatterns dedupes by id**
- **GitHub URL corrected**: fabricated `eastworld-ltd/memora` → real `4over7/Memora`

### Changed

- Project-level token display switched from `input + cache_creation + output` (work effort) to `+ cache_read` (API billed total) to match Dashboard
- Sidebar project list dimension switched from cwd basename to canonical group
- AI tool distribution now weighs by message count (was session count) — fair: a 5-message session vs a 500-message one is no longer treated as equivalent

### Internal

- Rust: 4 new tables + 7 dashboard aggregation SQLs + streak algorithm + shell parser AST in `memora-ingest`
- Dart: ~2000 lines of new inline UI (dashboard / share card / project grouping)
- Tests: cargo test all green; flutter test **617 passing** (dozens of new dashboard / grouping / shell lexer tests since v0.8.0)
- New deps: `qr_flutter ^4.1.0` + `path_provider ^2.1.4` (share card QR + save dialog)
- frb codegen re-run multiple times

### Known limitations

- **Dashboard history is sparse**: `usage_events` table only added in v0.9.0; pre-v0.9.0 days will show as zero (starts accumulating from now)
- **Local repos without git remote** (`git init` but never pushed) won't be auto-suggested by SuggestionEngine — use the right-click manual merge
- **Cross-machine sync not supported**
- Continue wizard for multi-member groups still uses single-cwd branches (semantics unclear; deferred follow-up)

## [0.8.0] — 2026-05-12

> 🔌 **Codex hook integration + one-day-dogfood-driven risk engine overhaul**. A day of focused dogfooding after v0.7.0 Lark Managed Mode shipped exposed a batch of v0.4-era implementation bugs, security design gaps, and UX papercuts. 23 commits spanning full Codex PreToolUse plumbing, rule tightening (audit showed ~1700 wasted LLM calls + security timeout hole), trust-script v2, and LLM perf tuning.

### Added

#### 🆕 Codex PreToolUse hook integration

Memora can now intercept Codex tool calls and share the same approval pipeline as Claude Code (deny-list / hard-allow / Risk Engine / Lark Managed):

- **Schema probe Phase 1**: dump-mode first to capture real Codex hook payload, confirmed field names match CC (`tool_name` is literally `"Bash"` / `"apply_patch"`), enabling near-1:1 reuse of CC handling
- **Phase 2 normalize**: V4A `apply_patch` custom-format parser — single-file Add → Write equivalent, Update → Edit equivalent, Delete/multi-file → Bash fallback through LLM gray (prevents silent-Delete pass-through)
- **Response protocol fit**: Codex only honors `permissionDecision:deny` (no allow/ask); timeout/allow empty stdout means pass — fix accordingly
- **hook_installer adds Codex PreToolUse entry**: timeout 86400s aligned with CC

See `docs/wiki/hooks-expansion-plan.md` Phase 3 design section for details.

#### 🆕 Trust-script mechanism (F11 v1 + v2)

User-managed hard-allow whitelist at `~/.memora/trusted-scripts.json` — bypass LLM + Beacon, hard-allow directly.

- **v1 path mode** (pattern has no space): e.g. `/Users/x/proj/build.sh`, `/Users/x/proj/scripts/*.sh`
- **v2 command mode** (pattern contains a space triggers it): e.g. `lark-cli im +messages-send --chat-id oc_xxx*`, `curl https://api.internal.example.com/*`, `psql -h prod-db.internal` — glob `*` crosses `/` to match args
- **Multi-segment evaluation (C-fix)**: chained commands (`cd && git status && lark-cli msgs-send`) are evaluated per segment; the whole chain hard-allows only if **every** segment is safe (matches readonly / git / build-test / trust pattern)
- **Settings UI**: Risk Engine → Trusted scripts list with add/remove
- **Cache instant sync**: hook reload-on-call, UI edits take effect immediately

#### 🆕 Lark Managed hook timeout configurable

Default 86400s (24h), configurable in Settings → Notification channels → Lark Managed → "Lark wait timeout" chip row (5min / 30min / 2h / 24h). Upgraded from v0.7.0's 1800s (Phase 1 conservative).

#### 🆕 LLM provider upgrade

- **DeepSeek V4 Flash GA**: default model bumped to `deepseek-v4-flash`, chip UI for one-click switch between v4-flash and v4-pro
- **DeepSeek V4 reasoning off by default**: RiskEngine calls drop from 5–30s back to 2–3s — local JSON decision doesn't need a reasoning trace
- **Chip candidate model UI**: Add/Edit dialog shows candidate chips beneath the model TextField
- **Silent migration**: legacy `deepseek-chat` / `deepseek-reasoner` auto-upgraded to `deepseek-v4-flash`

### Changed

#### 🛡️ Audit-driven rule tightening

Based on a 30-day, 18418-row risk-verdict audit (see `docs/review/historical-audit-2026-05-11.md`), ~1700 LLM calls were wasteful plus a batch of edge-case misclassifications. Each one fixed:

- `git push --force-with-lease` no longer false-positive in deny-list (the recommended collab usage); routed through LLM gray so user explicitly approves once (rewriting history shouldn't silently pass)
- `pnpm / yarn` whitelist expanded: `build/test/dev/start/lint/typecheck/tsc/format/check/preview/jest/vitest/playwright` etc., with multi-level cd-prefix stripping
- `$(...)` bail-out relaxed: strip single-quotes + quoted HEREDOCs first before deciding to bail (~500 LLM calls saved)
- Readonly whitelist expanded: `xargs / awk / sed -n / python3 -m json.tool / PlistBuddy print / od / xxd / who / sar / free / ss / ifconfig` etc.
- **SSH read-only probe hard-allow**: `ssh [safe-flags] <host> "<readonly inner>"` evaluated as a split — tunnel/forward flags forbidden, inner-must-be-readonly → hard-allow
- lark-cli read-only sub whitelisted: `chat-messages-list / messages-get / messages-mget / messages-reactions-list / chat-search / docs +fetch/search`
- deny-list `-m "..."` no longer false-positive on commit-message body: `stripShellLiterals` extended to strip the double-quoted string after `-m`/`--message`
- Multi-segment `git push` hard-allow miss fixed: `grep && git push origin docs/...` and similar no longer ping Beacon

#### 🛡️ Deny-list security hardening (A-fix)

In non-managed mode, a deny-list hit previously only popped Beacon for user decision. If the user didn't react in time → Codex-path hook timed out with empty stdout = Codex passes → dangerous command (`rm -rf` etc.) ran.

Fix: deny-list hit pops Beacon **and** schedules a 25s grace window. If the user doesn't respond in time → Memora writes deny response → hook outputs deny → Codex blocks. The user can still hit Beacon Allow within 25s to override (human keeps final say).

### Fixed

#### F5/F6/F7 follow-ups

- **F5 hook reconcile**: install now "clears old entries, rewrites" — fields like timeout sync on upgrade (v0.7's PreToolUse timeout 60→86400 didn't reach existing users' settings.json)
- **F5 marker strict matching**: based on first-token basename exact match — `echo memora-hook-failed` etc. no longer false-classify
- **F6 Lark multi-card disambiguation**: when multiple active cards exist and the user replies `y/n`, refuse to auto-match — send a separate P2P note pointing to per-card 👍/👎 reactions instead
- **F7 Beacon SHOW syncs latest risk state**: queued requests that receive a risk update show the latest suggestion at SHOW time, instead of staying stuck on "Analyzing..."
- **F7 pending cache leak fix**: evict on all 4 terminal paths — no more leak
- **F1 hook reason source-aware** (carried from v0.7): not hardcoded `"Beacon: user denied"` anymore — filled per Memora / Beacon / Lark / deny-list source
- **F2 cache-hit Beacon no longer flashes**: Future race + 30ms timeout against the synchronous-fast-return-before-SHOW issue
- **F3 risk-engine 3-state radio** replaces legacy "Risk Engine + Unattended" two toggles
- **F4 Lark self-approved card adds reply feedback**: in addition to the 🆗 emoji, posts a `✓ Approved / ✗ Denied` thread reply

#### UX + third-party review fixes

- `pnpm --filter <pkg> build` style workflows no longer route through LLM approval
- DeepSeek V4 latency previously stuck Beacon on "Analyzing..." — fixed
- **Open in Ghostty, two issues**: `cd` no longer passed as program name to login; no longer splits all existing windows
- CLI installer alignment: `memora-hook install` sub-command PreToolUse timeout 60→86400 + reconcile (avoids the 60s-stall surprise when a teammate installs via CLI)
- Export JSON now strips credentials by default: share/export and cross-machine migration no longer leak API keys
- `should_skip_project` changed to allowlist: original `.xxx` blanket rule false-positived on dotfile projects
- README sync-frequency description corrected from "Background sync every 15 seconds" to event-driven + 60s fallback

### Tests

- flutter test: 320 passed / 15 skipped (Lark v2-stale tests pending mock-arch rewrite)
- cargo test workspace: all pass (hook_installer 9 + Codex normalize 8 + deny_list 80 + trusted_scripts 22 etc.)
- flutter analyze: 0 issues

### Follow-up

6 tasks deferred: Codex Trust UX prompt copy / hooks version check switched to schema diff / Lark test mock rewrite / app.dart approval-orchestrator extraction / `~/.memora` auto-git Settings toggle / review_tests stale handling.

---

## [0.7.0] — 2026-05-11

> 🔒 **Lark Managed Mode is live**. Flip the toggle and AI tool-call approvals route through Lark P2P chat: ~90% auto-approved silently by the AI; the remaining ~10% fan out to both Beacon and Lark, first response wins. Walk away from your desk and your AI workflow keeps running — hooks now wait up to 30 minutes (Phase 1 conservative cap, Phase 2 will lift to 24 hours). **39 commits** including a stack of v0.4-era implementation bug fixes.

### Added

#### ① Lark Managed Mode (headline feature)

Settings → Notification channels → Lark Managed. When enabled, every PreToolUse approval routes to Lark P2P chat. Design highlights:

- **AI-first decisioning**: deny-list hits → silent reject (no notification); Risk Engine `low` / `medium` → auto-approve (Lark stays silent); only when LLM judges `high` or `ask` does the card go out for a human call
- **Beacon immediate / Lark deferred (v2 timing)**: at the desk, Beacon pops with 0 delay (v2 principle — local channel is never blocked by the LLM); away from the desk, ~5–10s later the LLM finishes and decides whether to also send Lark. First response wins (`first-response-wins`)
- **Lark approval UX**: reply `y`/`n` or 👍/👎 reaction → Memora adds 🆗 reaction ack on your reply + posts a `✓ Approved` / `✗ Denied` thread reply under the card so you see the outcome
- **Card carries AI suggestion from the start** (no more "analyzing..." pre-reply), 3:1 reduction in Lark messages
- **Hook-side timeout**: 1800s (Phase 1 conservative) / 86400s (Phase 2 24h cap ready)

Design docs: `docs/wiki/approval-modes-design.md` v2 + `docs/wiki/lark-managed-mode.md`.

#### ② Settings UI cleanup

- **Risk Engine mode as a 3-state radio** (replaces "Risk Engine + Unattended" two-toggle): Off / AI Advisory (default) / AI Auto-approve, single linear mental model
- **Lark channel toggle == Lark Managed toggle** (merged): one UI switch controls both channel enablement and managed config
- **Beacon tab merged into Notification channels**: Beacon and Lark Managed are both notification outputs, grouped under one tab
- **"Project role" renamed to "AI coding settings"**

#### ③ Blackboard 3-column collapsible for long LLM output

When the LLM emits 90+ items the page no longer overflows: top 8 shown by default, "Show remaining N" expands on demand.

#### ④ Commit timeline pagination

Project page commit chip shows the **real total count** (previously showed fetch list length — capped at 50 was misleading). "Show 50 more" button at the bottom fetches on demand.

#### ⑤ LarkChannel failure diagnostics

New `lastError` field + `~/.memora/logs/lark-*.log` log; UI surfaces the real error (no more generic "Lark CLI not installed").

### Changed

- **Approval modes consolidated to two**: dropped Mode B (Lark enabled without managed) — user base for that middle state is negligible; merged into Mode C
- **Non-managed mode does NOT fan out to Lark**: avoids Lark spam. Lark only goes out in managed mode when LLM says `high` / `ask`
- **`_isDefinitelySafe` shell parsing strips redirects**: `ls 2>&1 | head` no longer gets split on `&` and misclassified as ambiguous
- **Unattended `rec=ask` no longer auto-approved**: when the LLM explicitly asks for human judgment we shouldn't silently approve (previous bug)
- **Codex token parsing** (was always 0): Codex jsonl carries `event_msg.token_count` events, now mapped to Memora's 4-class fields per OpenAI semantics
- **Archived conversations collapsed**: main list shows unarchived only by default; trailing "📦 N archived" expander
- **Hook reason source-aware**: `permissionDecisionReason` no longer hardcoded `"Beacon: user denied"` — now filled with the actual source (Memora / Beacon / Lark / deny-list etc.)

### Fixed

A batch of v0.4-era implementation bugs cleared:

- **Beacon notification flashed for 1ms 67% of the time**: `onRequestParsed` is async but `_scanRequestFiles` didn't await — BeaconService raced to SHOW then got dismissed by the hard-allow path. Fix: await the callback so its decision lands before queueing
- **Double-Memora-instance race**: build.sh `osascript quit` only killed the LSDatabase-registered `/Applications` instance; the one launched directly from `build/` was left alone. `pkill -x Memora` was also wrong-case (the actual process name is lowercase `memora`). Fix: build.sh now does `pkill -x memora`
- **Beacon still flashed 67ms in cache-hit scenarios**: managed-mode callback now uses a Future race + 30ms timeout to avoid synchronous-fast-return-before-SHOW
- **Lark `y`/`n` text reply completely non-functional**: v0.4 `LarkChannel.pollOnce` only polled reactions, not text replies. Managed mode was effectively unusable. Added `+chat-messages-list --user-id` to pull P2P DM text
- **Blackboard / Drift / Spark JSON truncated**: Anthropic `max_tokens` was hardcoded to 2048 — not enough for long structured JSON output. Added `maxTokens` parameter; long-running tasks pass 8192 explicitly
- **`lark-cli` not found from macOS `.app`**: PATH was incomplete + lark-cli shebang `env node` couldn't find node. Fix: absolute path resolution + explicit PATH injection for child processes
- **Lark `--receive-id` deprecated**: switched to `--user-id` (P2P) / `--chat-id` (group)
- **Lark Card V2 schema `tag:action` deprecated**: replaced with `div + lark_md` text prompt row
- **`kDefaultLarkReceiver` hardcoded Leon's open_id**: changed to empty string + empty-receiver guard (previously anyone enabling Lark would default to sending to Leon's Lark — security issue)
- **Lark channel toggle was no-op**: v0.4 `onChanged` was missing the call to `LarkChannel.setEnabled(v)`
- **Managed mode: no reply feedback under self-approved card**: user replies `y`/`n` and only got 🆗 reaction, no "Approved/Denied" text. Added `LarkChannel.handleInboundEvent` self-reply

### Technical

- New `lib/src/managed_mode_service.dart` — managed config IPC (`~/.memora/managed-mode.json`)
- Heavy refactor `lib/src/channels/lark_channel.dart` — path resolution + env injection + lastError + reply polling + reaction ack + self-reply feedback
- New `lib/src/channels/channel_registry.dart::dispatch(channels:)` + `attachLateChannel()` — selective fan-out + deferred attach
- `crates/memora-hook/src/main.rs` — reads managed config for dynamic timeout + passes response `reason` through
- `crates/memora-core/src/hook_installer.rs` — CC `settings.json` `PreToolUse.timeout` 60s → 86400s

### Test

- `flutter test` — 282 passed / 15 skipped (v2-stale tests skipped pending mock-architecture rewrite)
- `cargo test --workspace` — all pass
- `flutter analyze` — 0 issues

---

## [0.6.0] — 2026-05-06

> ✨ Project view token stat upgraded from a single number to "total + 4-class breakdown on hover"; data layer now stores 4 token classes separately. Exported conversations auto-copy the file path to clipboard, and the default filename uses a human-readable timestamp.

### Added

#### ① Token stat chip + Tooltip with 4-class breakdown on project page

Previously the chip row showed only sessions / messages / commits — token data was visible on session cards ("2.5M tokens") but never aggregated to the project level.

**Change**: a purple token chip now shows project-wide total (formatted K/M/B). Hover expands 4 classes: `Input` / `Cache write` / `Output` (these three sum to total) + `Cache read` (labeled "not counted in total — re-reads of prior context", to avoid confusing it with the cache_read accumulation that v0.5.8 fixed).

#### ② Auto-copy file path to clipboard when exporting a conversation

The natural follow-up after saving is to paste the path back into an AI chat to continue from there — saves a manual copy. SnackBar now reads "Saved to X · Path copied to clipboard".

#### ③ Default export filename uses human-readable time format

`MerchantAI_recall_1778059262327.md` → `MerchantAI_recall_2026-05-06_18-21-02.md`. No `:`, filesystem/tooling friendly, lexicographic sort = chronological sort.

### Changed

- **Data layer: session tokens stored as 4 separate columns**: `SessionStats` adds `input_tokens / cache_creation_tokens / cache_read_tokens / output_tokens`. `total_tokens` is derived as `input + cache_creation + output` (cache_read still kept out of total). `sessions` table gets 4 ALTER columns; `pragma user_version=2` triggers a one-time full reingest to backfill old session rows (same approach as v0.5.8). **The first sync after upgrade will reingest all historical sessions**.
- **Rust API exposes 4-class breakdown to Flutter**: `ProjectInfo` / `SessionInfo` get 4 new fields each; `flutter_rust_bridge` regenerated.

### Test

- `flutter test` 297/297 + `cargo test --workspace` all pass + `flutter analyze` 0 issues
- Local dogfood: after reingest, chip shows project-level aggregate; Tooltip 4-class breakdown renders correctly

---

## [0.5.8] — 2026-05-02

> 🛠️ **Two latent bugs fixed**: ① long-session token count was O(N²) inflated (a 215.7M-tokens session was actually only a few M); ② large projects (10K+ messages) hit Blackboard 60s timeout. Plus two minor fixes.

### Fixed

#### ① Token count O(N²) inflation (affects all users)

`crates/memora-ingest/src/claude_code.rs::RawUsage::total_input` was summing `cache_read_input_tokens` into session.total_tokens. But cache_read counts "how many cached tokens this LLM call read" — in a long conversation, every prior message lives in prompt cache, and each Nth assistant inference reads the entire history out of cache once. **Summing cache_read across an entire session = counting the same content N times (O(N²))**.

A 410-message session producing **215.7M tokens** in the UI was caused by this bug (real independent content was about 1/40 of that).

**Fix**: `total_input = input_tokens + cache_creation_input_tokens`, no longer adds cache_read. Paired with a one-time data migration (`pragma user_version=1`): all sessions.raw_size set to -1, next sync triggers full reingest, session.token_count is overwritten with the new formula. **First sync after upgrade reingests all historical sessions**; UI token counts will gradually drop from inflated values to real values.

#### ② BiggerLadder-class large projects hit Blackboard 60s timeout

`lib/src/llm_service.dart::_callOpenAI` had a hardcoded 60s. BiggerLadder (50 commits / 14 sessions / 10269 msgs) clicking Blackboard reported `TimeoutException after 0:01:00: Future not completed`.

**Fix**:
- `complete()` accepts an optional `timeout`; Anthropic default 30s→60s, OpenAI default 60s→120s; Blackboard / Drift / Spark long tasks explicitly pass 180s
- Added `_postWithRetry`: `TimeoutException` / `SocketException` / `ClientException` auto-retry once (2s gap)
- On failure, UI no longer wipes the Blackboard — the previous result stays, with a red banner at the top "Refresh failed, showing previous result" + Retry button. Error dialog only when there's no previous result at all.

#### Minor fixes

- **Back button stops working after session→session switch**: `_pickSession`'s setState was unconditionally overwriting `_previousView`, so a session→session switch made `_previousView = _View.session`; clicking Back set view to session = no change = "button broken". Fix: only update `_previousView` when entering from a non-session view.
- **Beacon doesn't collapse when focus moves to non-coding app**: `checkAndNotifyWindow` guard was rejecting both `.notification` and `!isMouseOver`, but mouse hover is a hover state (not active state) and focus moving away is a stronger signal. Fix: keep only the `.notification` guard.

### Added

- **LLM call logs to `~/.memora/logs/llm-YYYY-MM-DD.log`**: in release builds, `debugPrint` is swallowed by macOS unified log. `_postWithRetry` now writes synchronously to a file, rotated by date, failures silently caught. One line per record, makes it easy to grep/awk-stat real latency vs input/output sizes.
- Design docs `docs/wiki/blackboard-timeout-fix.md` (this fix's plan) + `docs/wiki/session-summary-multilayer.md` (multi-layer session summary draft, ⏸ deferred).

### Technical

- `crates/memora-ingest/src/claude_code.rs:60-72`: `RawUsage::total_input()` formula tightened
- `crates/memora-core/src/db.rs:117-138`: `pragma user_version` data-migration mechanism
- `lib/src/llm_service.dart:223-380`: `complete(timeout)` + `_postWithRetry` + `_appendLlmLog`
- `lib/src/spark_service.dart`: Blackboard / Drift / Spark / SessionSummary explicit timeouts
- `lib/src/app.dart`: `_blackboardRefreshError` + UI red banner + `_pickSession` previousView guard
- Tests: `flutter test` 297/297 + `cargo test --workspace` 1/1 + `flutter analyze` 0 issues

## [0.5.7] — 2026-04-26

> ⚠️ **Critical fix for a long-latent db corruption root cause**: FTS5 full-text index segments grew out of control, causing `~/.memora/memora.db` to balloon to 6 GB. Eventually the disk filled up → SQLite `database disk image is malformed` → all ingest failed → UI data frozen. **All users should upgrade**.

### Critical Fixed

`crates/memora-core/src/db.rs::ingest_session` was in "full replacement" mode — every time the raw file's size changed (FSEvents fires on every jsonl append), it would `DELETE FROM messages WHERE session_id = ? + INSERT all`. In FTS5 contentless mode, DELETE writes a tombstone segment and INSERT writes a new segment; auto-merge couldn't keep up with the churn → segments accumulated to **943,557** (vs 45,216 messages → 21x abnormal) → fts_data 3.6 GB → db 6 GB → disk full → wal write ENOSPC → half-written frame → `database disk image is malformed`.

**Fix**: `ingest_session` now incremental — SELECT existing message id set first, only INSERT messages not in the set. Safe because CC is append-only and `parse_session` already dedupes. Effect: a sync of a jsonl that grew by 3 lines now produces 3 FTS segments instead of 500.

### Upgrade path for existing users

After auto-update brings v0.5.7, your existing db is still bloated. Manual hot fix:

```bash
pkill -f "Memora.app/Contents/MacOS/memora"
sqlite3 ~/.memora/memora.db "INSERT INTO messages_fts(messages_fts) VALUES('rebuild'); VACUUM;"
open /Applications/Memora.app
```

Tested locally: db **6.35 GB → 34 MB (99.5% reduction)** in ~2 seconds, zero data loss.

### Cumulative changes since v0.5.0 (intermediate v0.5.1–v0.5.6 dogfood, not separately released)

- **windowID ↔ session mapping**: Private AX API (`_AXUIElementGetWindow`) → focused window CGWindowID, bound to sessionId on hook trigger. Same ghostty multi-window can now precisely identify "which window has focus → which session"
- **Session summary cross-source synthesis**: LLM gets git branch + linked commits + prompt hard constraints to preserve version numbers / hashes / numbers
- **Same-app multi-window switching now refreshes Beacon**: Swift `fromAX` no dedupe + Dart removed project.id dedupe
- **iTerm2 BFS**: 4-level traversal `iTerm2 → iTermServer → login → zsh` to find shell
- **Auto-update helper auto-clears quarantine**: feishu/AirDrop transmitted DMGs now launch directly
- **build.sh staples .app before building DMG**: previously only DMG was stapled; .app extracted from DMG had no ticket and failed to launch offline / under VPN issues
- **Terminal windows use PID → cwd to find project**: Codex CLI / plain cd terminals can now expand Beacon

## [0.5.0] — 2026-04-22

> Auto-update goes live + Beacon focus-window priority + per-session retrospective summaries + 0 warnings. **From this version, you no longer need to manually download DMGs.**

### Added

- **Auto-update**: app launch silently queries GitHub Releases API; new version triggers **background DMG download** to systemTemp. When ready, a purple banner appears at the top of the main window: "Memora vX.Y.Z ready · restart to install". Click "Restart now" → main process writes a helper bash (hdiutil attach → cp .app → detach → relaunch) then `exit(0)`; helper silently completes the swap and launches the new version. Settings → About also has a "Check for updates" entry showing progress / retry. **No auto-restart** — you might be debugging, force-restart would lose context.
- **Per-session retrospective summary**: each session card under "DIALOGUE · 过程" now shows an LLM-generated summary in your UI language. Prompt does NOT write commit-message-style "what was done"; instead covers three angles:
  - **Origin**: why you started this session (what bug, what to build, what to explore)
  - **Process**: what was discussed, directions taken, things tried, blockers hit
  - **Progress**: where it landed (done / decided / pending / still discussing / stuck)

  Goal: help you later glance at the session list and judge "is this relevant to what I'm looking for now?"
  - Triggered by clicking the **Blackboard** button (button shows progress "Summarizing 12/33")
  - Cached at `~/.memora/session-summaries/<session_id>.json`, fingerprinted by `messageCount` — no conversation update means no LLM call on next click
  - 3-way concurrent (avoids serial latency on 30+ sessions)
  - No LLM configured → row silently hidden, no empty space

### Fixed

- **Beacon hijacked by background hook from another project**: while editing in Memora's window, a background `claude` session in `speakout` would trigger a Hard Allow hook and Beacon would suddenly switch to showing speakout. Fix: `notifyActiveProject` simplified to only record `_lastHookProjectPath` (used as fallback when window title is empty), no longer writes `_lastMatchedProjectId` or pushes expanded state. **Window focus is now the SOLE source** of Beacon's project context.
- **Approval dismiss didn't respect user's prior intent**: previously `dismissNotification` hardcoded "foreground app is coding-class → expanded", contradicting "user manually collapsed before approval popped → should return to collapsed after dismiss". Added `stateBeforeNotification` snapshot — `dismissNotification` restores it preferentially, only falling back to old "frontmost app type" heuristic for cold-launch direct approval.

### Technical

- **0 warnings**: previously `flutter analyze` had 20 issues + Swift compiler 1 unused var. All cleaned. `flutter test`: 297/297 pass.
- New `lib/src/update_service.dart` (slimmed-down port from speakout, ~230 lines).

## [0.4.19] — 2026-04-21

Beacon expanded-state multi-session aggregation + project-level agent config diff.

### Added
- **Multi-session aggregation in Beacon expanded state** — the previous single-session description ignored Memora's unique angle over CC's in-window recap (CC can't see other windows). Now up to 3 active sessions are aggregated, one per line, with a `(当前)` marker on the session the user is focused on, plus an optional last-line "待你决定: ..." when any session actually needs a decision.
- **Accurate "which session am I in" detection** — hook writes `ppid` (= `claude` process PID); Dart maintains `_sessionByPid`; foreground terminal PID `pgrep -P` recursion finds CC descendants; `pgrep -x claude` + `lsof -p <pid> -a -d cwd` gives the ground-truth "how many claude processes live in this project" as the upper bound. Falls back to transcript mtime when hook info isn't available.
- **Dynamic height for Beacon expanded summary** — measures actual text height with `NSString.boundingRect` and clamps to 3–6 lines (51–102pt). Long multi-line summaries no longer get truncated by a hardcoded 48pt × 3-line limit.
- **Project-level agent config diff** — when 2+ agent configs coexist (`CLAUDE.md` / `AGENTS.md` / `AGENTS.override.md` / `.cursorrules` / `.claude/CLAUDE.md` / `.codex/AGENTS.md`), the L2 section header shows a "对比 & 同步" button. Dialog shows side-by-side LCS line-level diff with red highlighting; column titles are clickable to open the file in the system default editor.

### Fixed
- **LLM making things up from non-conversation metadata** — `file-history-snapshot` and similar records weigh 5KB+ each and were filling up the 2000-byte tail window, pushing actual conversation out. New transcript pre-filter keeps only User/AI text; tail read expanded from 2000 → 12000 bytes → 1800 chars filtered per session.
- **Wrong project displayed due to async race** — `_sendExpandedData` has multiple awaits (DB / LLM / file); a slow old request could land after a newer match. Added `_lastMatchedProjectId` guard in `_pushExpandedData` to drop stale updates.
- **"Zombie" sessions in hot list** — three-layer filter: jsonl mtime < 2h + dead `_sessionByPid` ppid removed + capped by number of alive claude processes in this project.
- **Literal `\n` shown as text** — prompt was using `'\\n'` (two-char) which some LLMs echoed verbatim. Switched to real newlines + defensive `replaceAll(r'\\[nN]', '\n')`.
- **Summary char limit** — 80 → 140/180 (aligned with tweet mental model).

## [0.4.4] — 2026-04-21

Fix for CC v2.1.114+ queued-prompt messages being silently dropped from Memora's UI.

### Fixed
- **Queued prompts went missing in the conversation view** — CC v2.1.114 started recording user prompts that arrive while a tool is running as two new event types: `type:"queue-operation"` (transient enqueue record) and `type:"attachment"` + `attachment.type:"queued_command"` (written when CC actually processes the queued prompt, with the text in `prompt`). Memora's ingest matched only `user` / `assistant` and dropped both — the user's bubble vanished and the AI appeared to be answering into thin air. Fix: add `RawAttachment` struct and a dedicated branch for `queued_command`; keep `queue-operation` dropped (the attachment record is sufficient, avoids double-insert). 2 new unit tests.
- **Historical sessions backfill automatically** — sessions in `~/.memora/raw/claude-code/` containing queued_command records get re-parsed on the next sync cycle after upgrading. No user action required.

## [0.4.3] — 2026-04-20

Security fix for `git -C <path>` deny-list bypass, plus clickable image references in conversation history.

### Fixed
- **`git -C /path ...` bypassed deny-list (security)** — CC frequently uses `git -C /abs/path <subcmd>` to run git in a specific directory, but all 7 deny-list git rules were anchored as `^git\s+push\s+...`. A crafted `git -C /victim push --force` sailed past the regex and landed in the LLM layer — where it could be approved. The hard-allow regexes (`_gitReadCmd`, `_gitWriteCmd`) had the symmetric miss: `git -C /path log ...` needlessly waited 7–8s for the LLM. Fix: new `kGitCmdPrefix` fragment in `helpers.dart` covering `-C <dir>`, `-c <k=v>`, `--git-dir[=|space]<path>`, `--work-tree[=|space]<path>` (repeatable, optional). Wired into both hard-allow regexes and all 7 deny-list git rules. 5 prefix-bypass regression tests.

### Added
- **Image references in chat history are clickable** — `[Image: source: /abs/path.png]` (CC attachment metadata) now renders as a purple "📎 图片" link; tap opens the file with the system default viewer (`open`). `[Image #N]` placeholders without a path render as grey labels. SnackBar explains when the file is no longer on disk. Minimal scope: no copying, no persistence. `parseMessageSegments` (pure Dart) + `SelectableText.rich` + `TapGestureRecognizer`. 9 edge-case tests.

## [0.4.1] — 2026-04-20

Polish release for Unattended Mode.

### Fixed
- **Hard Allow missed quoted pipes** — `_isDefinitelySafe` split commands by `|;&` without respecting shell quotes, so `grep "A\|B\|C" file` split into broken segments and fell through to the LLM path. Added shell-aware preprocessing: bail out on `$(...)` / backticks; otherwise strip `"..."` / `'...'` before splitting. Common grep-with-alternation now hits layer-2 hard-allow again — no notification, no LLM wait.
- **Auto-allow panel lingered 1–2s** — after the LLM returned `allow` in Unattended Mode, `_autoAllowRequest` wrote the response file + deleted the request file, but the native Beacon panel stayed visible until `BeaconService` hit its next scan cycle. New public `BeaconService.dismissById(reqId)` synchronously clears active id, advances the queue, and fires a native dismiss. Same fix applies when Lark is the first responder.
- **Expanded Beacon panel blocking content** — clicking an empty area of the expanded panel used to do nothing. Now it collapses back to the pill so you can see what's behind; the panel auto-re-expands on the next window-title change. "Open in Memora" is still available via the explicit button.

## [0.4.0] — 2026-04-18

Risk Engine + Channel abstraction + two operation modes. Memora now has judgment, not just notification.

### Added
- **Channel abstraction** — `ChannelRegistry` dispatches each request to all enabled channels (Beacon local, Lark remote), first-response-wins, others dismiss.
- **Risk Engine (three-layer)** — Hard Deny (`rm -rf`, credential paths, `git push --force` ...) / Hard Allow (project edits, read-only commands, build+test, git day-to-day) / Gray-area → LLM advisor (DeepSeek / Claude / OpenAI) with static + raw fallbacks.
- **New approval UI** — semantic verb, AI recommendation, highlighted key parameters. Replaces raw shell display.
- **Two operation modes** — **Normal (default)**: everything outside deny/hard-allow prompts; LLM verdict shown as advice. **Unattended (opt-in)**: LLM `level != high && rec != deny` → auto-approve.
- **Auto-refresh** — FSEvents watch on `~/.memora/raw/` + 60s polling safety net. Sessions update without pressing refresh.

### Fixed
- Project-mismatch bug (case-insensitive + longest-prefix match).
- Accessibility permission revocation from ad-hoc signed builds (CLAUDE.md now forbids `flutter build + cp` — use `./build.sh`).
- Hook protocol: `requestDetail` fallback for missing `toolInput`; path regex for spaces.
- Deny-list tightening: -86% false positives (evaluated on 13005 real commands, `docs/risk-evaluation-report.md`).

Full details: see [release v0.4.0](https://github.com/4over7/Memora/releases/tag/v0.4.0) and in-repo `CHANGELOG.md`.

## [0.3.1] — 2026-04-08

### Critical fix
- **Hook adhoc signing → Developer ID** (`build.sh`): v0.3.0 shipped with cargo-default ad-hoc signed `memora-hook`. macOS 14+ Gatekeeper SIGKILLs ad-hoc signed CLI binaries at exec time, so all PreToolUse / PostToolUse hooks silently failed on user machines after install — Memora captured zero hook events. v0.3.1 re-signs the hook with Developer ID Application before it's frozen into the .app via `include_bytes!`. The hook's CDHash propagates through Apple notarization, so users get full hook permission via online CDHash lookup. **Anyone running v0.3.0 should upgrade.**

### Added
- **Hook version check in Settings** — Settings → Hooks displays installed `memora-hook` version vs expected, with amber warning + reinstall instructions on mismatch. New `--version` flag on `memora-hook` enables this.
- **Configurable Beacon notification sound** — 14 system sounds (or None) selectable in Settings → General with preview button per option.
- **Settings UI redesign** — Two-pane layout (760×560) with macOS-style left sidebar: General / LLM / Personas / Hooks / About. Replaces single-column scrolling layout.

### Fixed
- **Beacon expanded panel text overlap** — stale `NSTextField` subviews accumulated across `updateState` calls. Now uses a `dynamicContainer` pattern that wipes all dynamic subviews on each transition.
- **Beacon click intent** — clicking anywhere previously navigated to the main app. Now only the explicit "Open ↗" hit rect triggers navigation.
- **Display dropdown stale on monitor hot-plug** — refresh via Swift→Dart `beacon:displaysChanged` push + `PopupMenuButton.onOpened` re-fetch.
- **Beacon sentinel liveness** — added `kill(0)` check so a stale sentinel PID never allows requests after the matching Beacon process has crashed.
- **Hook protocol — empty stdout ≠ allow** — hook now always writes explicit `permissionDecision` JSON, never relying on Claude Code's silent default.

### Technical
- New Rust API `hook_version_status()` exposed to Dart via flutter_rust_bridge as `check_hook_version()`.
- `build.sh --no-bump` flag added for release builds against an exact pubspec version.
- `NSScreen.didChangeScreenParametersNotification` listener invokes Swift→Dart method channel callback for live display refresh.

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
