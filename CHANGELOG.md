# Changelog

All notable changes to MacMCP are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
MacMCP is in early development, so tools and policy keys may change before 1.0.

## [Unreleased]

## [0.1.2] - 2026-12-20

### Added

- Local scripting-dictionary discovery with `mac_script action=dictionary app=`, without running code or requesting
  Automation permission. Click results can suggest an unambiguous, already-exposed same-named menu command.
- `mac_snapshot since=sN` for changes since a retained snapshot on the same connection, and
  `mac_screenshot app=... annotate=true` for images labelled with existing accessibility refs.
- Structured MCP results alongside text/images, opt-in progress notifications, and person-configured
  `--require-consent` for connection-local action consent through form elicitation.
- `browser=chrome` on `web_*`: a fresh headless Google Chrome profile and incognito context, with web policy checks,
  verified form typing, session-local node IDs, disabled downloads and no local-file uploads.
- Per-client `mac-mcp --background` opt-in: AX actions and verified text writes, guarded PID-targeted keys,
  nonactivating app launches and window-filter screenshots/OCR. Pointer/foreground fallbacks and unsupported
  guard contexts refuse; instructions, tool results and `mac_doctor` identify the mode.
- A kill switch for the person at the Mac: ⌃⇧⌘\ (or the menu bar item's "Stop and pause agents", or `mac-mcp pause`)
  stops the running action and pauses agents. Only `mac-mcp resume` in Terminal resumes. A menu bar item shows when
  an agent is driving; `--hide-indicator` hides it. The pause state survives restarts.
- `mac-mcp setup`: a guided first run that opens the right System Settings panes and waits for the grants.
- `mac-mcp install --client` and `uninstall --client` for Claude Code, Claude Desktop, Codex, Cursor and VS Code. They
  edit only MacMCP's entry, keep a backup in MacMCP's protected support folder, and refuse files they can't parse.
- A Claude Code plugin with a driving-macos skill: `/plugin marketplace add Playback-Software/mac-mcp`.
- `scripts/measure-actions.py` and `MAC_MCP_DEBUG_ACTIONS=1` for per-action walk counts and timings.
- [Benchmarks](docs/benchmarks.md): the 31-task agent suite with Claude Haiku 5.5, and action timings.
- `CONTRIBUTING.md` and this changelog.
- A `VERSION` file at the repo root. `scripts/build.sh` reads it, and a unit test fails if the CLI's version differs.
- A GitHub Actions workflow that builds, runs the unit tests and runs `scripts/lint-blocking.sh` on a macOS 26
  runner. The OCR unit test skips itself when `CI` is set.
- README sections for a first task, updating and uninstalling.

### Changed

- Settling listens for accessibility changes and samples less often when notifications are supported. Signature
  verification and polling remain the fallback; notifications alone never prove that the UI is settled.
- `mac_snapshot` output over its budget keeps controls ahead of text, keeps the focused and selected rows and the
  window's bottom controls, collapses runs of similar list rows, and marks each gap.
- Actions refuse a ref that was never shown (a guessed one); find it with `query=` or a new snapshot.
- Tool descriptions and server instructions are about 27% shorter, and say to trust an action's diff rather than
  snapshot again.
- Actions reuse settle's final walk for the report: clicks and menu commands are about 16% faster.
- Protected-path checks resolve the protected locations once per check, so a 5,000-file Finder selection is checked
  in about 1 s instead of 13–26 s.
- OCR hands frames to Vision directly and, within one `mac_wait`, skips frames that haven't changed.
- VS Code's, VS Code Insiders' and Cursor's user folders are protected like other AI clients' settings.
- `scripts/build.sh` and `scripts/setup-signing.sh` stop with a fix when full Xcode or Swift 6.1+ is missing, and
  `build.sh` ends with a hint when `~/.local/bin` isn't on `PATH`.
- `swift test` prints a notice when it skips the integration tests, pointing at `scripts/integration.sh`.
- `scripts/soak.py` fails, rather than passing, when MacMCPTestHost isn't installed or never launched, and counts a
  skipped hang phase as a problem unless `--no-chaos` was passed.
- `scripts/protocol-probe.py` has a shebang and is executable.

### Fixed

- Accessibility observers retain notification names through registration and are reused across actions to avoid
  registration crashes.
- Pointer actions on remote Open/Save file panels and their popup menus work again: input is bound to the panel's
  service processes, but only for a freshly verified panel attached to the target app. Drag destinations are resolved
  separately and checked against the policy.
- Finder selections stay readable when a known leaf item repeatedly fails to list its children, provided its name and
  URL can still be read. Rows, containers and unreadable sidebar or list items still fail closed.
- Usage reports exclude diagnostic probes from real use and keep multiline details on one row.
- Accessibility notifications count quiet time from delivery, and settle polling stops at the remaining quiet
  interval, avoiding unnecessary delay after an action.
- `mac_script` refused every allowed app that had a window on macOS 27: its open-documents check required the window
  server and Accessibility to list the same number of windows, and macOS 27 adds offscreen helper windows to every
  app. The check now matches each window to its Accessibility element by window ID, and skips only offscreen helper
  windows whose title is present and empty (read with Screen Recording); a document window always has a title.
- `mac_script` refused every reference to an app's documents or Safari's tabs: the document gate's own inventory
  query encoded "every" with the wrong descriptor type, so apps rejected it. The gate now works as documented.
- `mac_menu` accepts a path sent as a JSON array inside a string (`"[\"File\", \"Save As…\"]"`).

### Documentation

- The policy reference describes `shortcuts.timeout_seconds` and `alert_cooldown_minutes`.
- The README says `build.sh` picks a login-keychain identity only when there is exactly one; with several it asks for
  `MAC_MCP_SIGNING_IDENTITY`.
- The policy docs say MacMCP 0.1.0 approved nothing; the `approved-policy` item came from development builds.

### Removed

- The stale `baseline/m5.sh` and `baseline/m10.sh` evaluation scripts.

## [0.1.1] - 2026-10-29

Security, reliability and performance fixes from a full review of 0.1.0.

### Security

- **Policy approval.** A change that loosens `policy.json` applies only after a person runs `mac-mcp policy approve` in
  Terminal, which records it as an append-only record in the login keychain. `mac-mcp policy status` shows what's in
  force and what's waiting, `--expect-sha256` approves exactly the bytes a script wrote, and `mac-mcp policy prune`
  removes old records. Tightenings apply at once. Duplicate keys are rejected. An optional root-owned managed policy
  in `/Library/Application Support/MacMCP` suits unattended Macs.
- **More refusals.** Side routes to denied apps and protected files are checked at each input step: Finder selections,
  previews, drags, renames and pastes; Open and Save panels and Go to Folder; `open=`; Services hotkeys in any
  language; key sequences, including those `mac_type` sends; and keys after an app switch. Password managers are
  denied by default.
- **Protected files.** Keychains, common credential stores and files that run code (shell startup files, Git
  configuration, AI clients' settings) are protected, following links, aliases and hard links. Concealed clipboard
  contents are refused, and so is input while a macOS security prompt is up.
- **Gated scripts.** `mac_script` compiles in a sandboxed host and runs in a disposable host behind an Apple-event gate
  that checks every event: Standard Additions are off by default, file parameters are checked against protected paths,
  documents and tabs are checked per event, and page JavaScript needs `web.eval_allowed`.
- **Untrusted text.** Screen and web text is marked with a per-response token that page text can't forge.
- **Audit log.** Typed text, keys, script source and URL secrets are redacted, and write failures are reported.

### Fixed

- Blocking IPC, file locks and subprocesses run on dedicated threads with bounded guard pools that replace stuck
  workers, never on Swift's cooperative pool. Subprocesses have output caps and process-group cleanup.
- Protocol frames, queues and write times are bounded, and session admission is fixed.
- Refs stay honest across snapshots, ids stay unique across restarts, tree walks are iterative and settle is
  deterministic.
- The Safari bridge restarts a `safarimcp` that lost its Safari. Windowless menu commands, and actions that close an
  app's last window, report correctly.

### Changed

- `scripts/build.sh` stages, verifies and swaps the install atomically, with rollback.

### Upgrading from 0.1.0

Run `git pull`, `scripts/build.sh` and `mac-mcp doctor`. On its first start, MacMCP records your current `policy.json`
as the approved policy in your login keychain, and says so once if it's looser than the defaults. After that,
loosening it needs `mac-mcp policy approve`.

## [0.1.0] - 2026-10-26

The first public release: a Model Context Protocol server that lets AI agents see and drive macOS apps through the
accessibility tree.

### Added

- 23 tools: `mac_snapshot` returns compact rows with element refs; actions re-resolve their target, hit-test before
  clicking, verify typed text and answer with a diff; `mac_wait` waits for conditions instead of fixed sleeps.
- A signed `MacMCP.app` LaunchAgent that holds the Accessibility and Screen Recording grants across rebuilds, and the
  `mac-mcp` CLI relay, which also works over SSH. A GUI lease lets only one session drive at a time.
- Menu commands by path, AppleScript in apps the policy allows, Shortcuts, OCR for canvases, and `web_*` tools for a
  separate automation Safari.
- A per-machine `policy.json`, an audit log with typed text redacted, refusals for macOS security prompts and password
  fields, and `mac-mcp doctor`.

[Unreleased]: https://github.com/Playback-Software/mac-mcp/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/Playback-Software/mac-mcp/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/Playback-Software/mac-mcp/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Playback-Software/mac-mcp/releases/tag/v0.1.0
