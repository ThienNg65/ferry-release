# Changelog

Public release notes for Ferry. Download binaries from [Releases](../../releases).

## 1.16.0 (2026-12-26)

### Features

* **files:** add synchronized browsing for lockstep dual-pane navigation, refs #429
* **monitor:** add interactive remote process explorer
* **sites:** import sites from MobaXterm and Termius CSV files
* **terminal:** Live SSH syntax highlighting (Sysadmin & Network presets + custom regex rules)
* **ui:** keep work visible and transfers safe

### Bug Fixes

* **ci:** install npm dependencies in release-pr-checks
* **ci:** pin valid actions/github-script v7 SHA in event bridge
* **fs:** guard and time out remote SFTP copies
* **linux:** cache and replay direct endpoint on renderer init
* **linux:** clear direct endpoint cache on exit and verify replay
* **mas:** gate ProBadge, holiday promo, and UpgradeProDialog on license.loaded
* **mas:** hide unavailable license actions in Store builds
* **monitor:** catch unhandled rejections from post-kill refreshOnce and cancel pending TERM timer
* **ui:** consolidate overlapping connection error notifications
* **update:** fail closed without packaged signing key

### Miscellaneous Chores

* **ci:** disarm event bridge for local reconcile-first controller
* **ci:** migrate event bridge to Ferry Scrum and remove legacy phase/approval workflows

### Continuous Integration

* bump googleapis/release-please-action

## 1.15.0 (2026-12-21)

### Features

* **ui:** add reusable Holiday Seasonal Theme and Lifetime 25% Holiday Discount promo

## 1.14.1 (2026-12-17)

### Bug Fixes

* **release:** compare public asset blobs by Git SHA for &gt;1MB files

## 1.13.0 (2026-12-15)

### Features

* **distribution:** add Linux WebKitGTK shell, packaging, and macOS Direct DMG
* **release:** wire Linux x64 and gated macOS Direct publishing
* **ui:** refine flat-edged prism glass panels, analogous ambient wash, and frosted overlays
* **updater:** support signed cross-platform direct updates for Linux and macOS

### Bug Fixes

* **license:** use stable OS machine identifiers
* **macos:** bound sidecar shutdown and handle EOF
* **macos:** gate dev hooks from release builds and validate WKScriptMessage origin
* **msix:** set Package/Properties/DisplayName to Ferry - SSH Client
* **sidecar:** use platform opener for external files

### Documentation

* **release:** replace legacy v0.18.1 bridge guidance in public README template

## 1.12.0 (2026-12-12)

### Features

* **Workbench & AI Companion:** Updated the Ambient Inset Workbench layout and AI Companion experience.
* **Site Management:** Redesigned the site management interface with a global status indicator and smooth scroll fade.
* **Signed App Updates:** Added cryptographic Ed25519 signature verification for update manifests.
* **Microsoft Store:** Added an in-app review prompt with automatic cooldowns on errors.

### Improvements

* **File Browser Layout:** Moved file navigation next to the path bar and anchored panel collapse controls to their edges.
* **Interface Polish:** Improved tooltips, keyboard focus rings, delayed loading indicators, quiet prefetching, and smoother pane resizing.
* **Responsive File Panes:** Refined narrow file pane headers, active pane highlights, and keyboard focus behavior.

### Bug Fixes

* **Live Log Tailing:** Added renderer acknowledgement throttling so high-volume log tails stay responsive.
* **Transfers & Remote Editing:** Stopped stalled edit re-uploads cleanly instead of hanging, and checked SFTP liveness per channel rather than per request.
* **Session & License Stability:** Preserved cleanup state across disconnects and failed reconnects, kept proxy banners intact while absorbing late SSH stream errors, and revalidated licenses hourly while the app remains open.

### Security

* **Editor Macros:** Executed user macros inside an isolated QuickJS sandbox instead of `new Function`.
* **Host & Proxy Hardening:** Closed security gaps in external file opening, proxy secret handling, AI quota checks, and the dock resizer.

## 1.11.0 (2026-12-09)

### Features

* **license:** refine Free/Pro limits, add Pro customization gates, and update paywall copy

### Bug Fixes

* **license:** align in-app refund window (7-day), AI quota copy, and TERMS.md

## 1.10.1 (2026-12-09)

### Bug Fixes

* **release:** deduplicate 1.10.0 changelog and gate release PRs

## 1.9.1 (2026-12-03)

### Bug Fixes

* **unzip:** skip POSIX shell tests on Windows runners

## 1.8.1 (2026-12-02)

### Bug Fixes

* reliability, recovery & hardening remediation
* **sidecar:** guard wsExtension exitProcess to fire at most once
* **ui:** eliminate panel toggle/maximize lag, dock overlap, and 3-pane resizer jank

### Miscellaneous Chores

* **scripts:** add deterministic v1.8.0 Dark & Light hero demo recorder

### Continuous Integration

* filter macOS external-link check and parallelize verify

## 1.8.0 (2026-12-01)

### Features

* **ui:** apply 2026-12-01 UI audit (phases 0–7, Log Tail LT-A–LT-D)

## 1.7.1 (2026-12-01)

### Bug Fixes

* **ssh:** use portable octal escapes for remote delete paths

### Miscellaneous Chores

* migrate Node.js 22 to 24 LTS

## 1.7.0 (2026-11-30)

### Features

* **editor:** upgrade built-in editor with multi-tab, resizable layout, DevOps linting, and code personalization
* **macos:** native sandboxed Mac App Store shell (Phase 2, #213)
* **macos:** native WKWebView shell running the Vue UI and sidecar over stdio (M1)
* **macos:** persist picked files and folders with security-scoped bookmarks (M2)
* **mas:** hide update controls when an app store manages updates
* **mas:** sign and package Ferry as a Mac App Store .pkg
* **mas:** sign and package Ferry.app as a Mac App Store .pkg
* **mas:** store-managed detection for Mac App Store and sandbox entitlements
* **sites:** export saved sites to standard OpenSSH config
* **ssh:** add per-host SSH port forwarding manager (-L/-R tunnels)

### Bug Fixes

* **files:** refresh archive operation target directories
* **macos:** keep fs grants out of the sidecar's bookmarks.json; add scripted self-test hook (M3)
* **macos:** open external HTTPS links from WKWebView
* **mas:** add network.server entitlement so Neutralino's local server can start in the sandbox
* **mas:** escape backslashes when building plutil key paths
* **session:** unify session teardown, IPC error codes and synced UI prefs
* **ssh:** block remote-root aliases before recursive deletion
* **ssh:** bound remote SFTP read stream completion

### Documentation

* **legal:** cover macOS in Terms and bump legal version to 1.2
* **legal:** cover macOS in Terms security notice and bump legal version to 1.2
* **legal:** macOS privacy policy and legal version 1.1
* **macos:** local signing identity section
* replace local signing identity section with dev-build note

### Code Refactoring

* **mas:** fold signing and pkg packaging into pack-macos

### Tests

* restore localStorage in happy-dom tests on Node 25+

## 1.6.0 (2026-11-27)

### Features

* **companion:** audit remediation, SSE streaming, quick bar, snippets & split layout

### Documentation

* tighten wording in docs and UI copy

## 1.5.0 (2026-11-27)

### Features

* **companion:** add Ferry Companion assistant, What's New, tour, and privacy-checked issue reporting
* **diff:** add built-in local vs remote text diff viewer
* **files:** support Ctrl+C / Ctrl+V copy and paste for files and folders
* **transfers:** add live bandwidth speed limit selector and MB/s unit support

### Bug Fixes

* **bookmarks:** guard non-array bookmarks in deleteForSite
* **ci:** exclude fork PRs from release VERSION sync
* **edits:** mark remote-changed conflicts as unsaved
* **files:** include UI display preferences in FileRow v-memo
* **files:** mount EditorDialog for local file pane
* **fs:** fall back when POSIX rename extension fails
* **ipc:** validate fs and sync IPC payloads at runtime
* **ipc:** validate history, operations, and window IPC payloads
* **palette:** hide selected file actions when disconnected
* **privacy:** remove upgrade and migration backups during deleteAllData
* **release:** add automated duplicate changelog guard and tests
* **release:** reconcile stale VERSION file with Release Please manifest
* **sites:** fall back to default OS username for PuTTY and WinSCP imports
* **sites:** surface backup validation errors as VALIDATION SshError
* **ssh:** propagate recursive delete timeout and cancellation

### Documentation

* add GitHub Sponsors FUNDING.yml and README section
* align CI/CD runbook and README with current workflows

### Miscellaneous Chores

* harden logging, store migrations, timeouts, and IPC validation

### Continuous Integration

* align pinned Node.js version with dependency engines
* **release:** sync VERSION file on release PR

## 1.4.0 (2026-11-24)

### Features

* **automation:** add phase labels and Director approval gate

### Bug Fixes

* bound OS drag-and-drop staging entry count and depth
* **fs:** preserve active OS-drop staging sessions
* **monitor:** calculate process RSS with remote page size
* **security:** scope public release token to publishing steps

### Tests

* isolate DPAPI tests from the installed user profile

## 1.3.4 (2026-11-23)

### Bug Fixes

* contain sidecar RPC handler rejections across transports
* **files:** clean staged OS drops after local moves
* **security:** serialize DPAPI master-key initialization
* **sessions:** avoid empty tabs state during closeTab for sync watchers
* **ssh:** bound streamed SSH line buffers
* **transfer:** reject symlinked tree download destinations
* verify ownership before staged-drop cleanup

## 1.3.3 (2026-11-22)

### Bug Fixes

* preserve UTF-8 across SSH output chunks
* **ssh:** preserve UTF-8 across remote output chunks

### Documentation

* **marketing:** add marketing kit, WinGet 1.3.2 manifests, and automated public README sync

### Tests

* **ssh:** clarify UTF-8 chunk boundary coverage

## 1.3.2 (2026-11-21)

### Bug Fixes

* remediate Modern Glass UI audit regressions and UX polish

### Miscellaneous Chores

* remove legacy Electron references and upgrade shims

## 1.3.1 (2026-11-21)

### Bug Fixes

* address tab-close review findings and guard SSH teardown
* preserve graceful SSH shutdown with forced fallback on error
* preserve terminal Ctrl+W word deletion
* restore Site Management after closing tabs with Ctrl+W or middle-click
* restore site picker immediately on every tab close

### Tests

* align tab close verification with strict TypeScript patterns
* await file pane imports before teardown
* format tab close regression coverage
* wait for file pane imports before teardown

## 1.3.0 (2026-11-21)

### Features

* **distribution:** prepare WinGet community package for Ferry

### Bug Fixes

* **a11y:** restore file grid ownership and virtual row positions
* **ci:** verify exact release commit before publishing, closes #136
* isolate Quick Connect bookmarks by SSH port, closes #108
* preserve OpenSSH wildcard defaults during session import, closes #120
* preserve remote ZIP archives on compression failure, closes #113
* **security:** harden sidecar RPC and patch vulnerable dependencies
* validate portable ZIP before replacing release artifact, closes #137

### Documentation

* add Ferry security policy

### Build System

* **deps-dev:** update Vite and Vitest together

## 1.2.3 (2026-11-20)

### Bug Fixes

* close SFTP editor uploads after finish
* compare numeric updater versions without rounding (f8a3041, c5fa882)
* fall back to SFTP on remote listing metadata errors
* fall back to SFTP when remote entry metadata fails
* isolate local ZIP staging from its input tree
* keep quiet live log tails connected (21a1d6e, 6259499)
* preserve an existing MSIX when packing fails
* preserve editor changes during asynchronous saves
* preserve edits during delayed discard and editor handoff
* preserve existing local ZIP on compression failure
* preserve MSIX package context during sidecar startup (fdb2e15, 9f0fd7b)
* preserve the original when remote editor staging is denied (c1cd473, 2fa2c26)
* preserve unsynced editor copies across timestamp changes
* reject premature local ZIP stream closure (5b6b046, 65f88d4)
* reject premature SFTP editor upload closure
* resume paused SFTP transfers after reconnecting (95bcad0, fcb3088)
* stage local ZIP before replacing destination
* verify renderer IPC in the MSIX startup smoke test

### Documentation

* align Ferry architecture guidance with Neutralino (b3cc2da, fba1ed7)

### Code Refactoring

* simplify staging cleanup

### Tests

* cover existing ZIP preservation and atomic replacement
* exercise remote directory metadata failure in Python
* fault-inject local ZIP early close, disk errors and abort
* guard against partial fast remote listings
* pause reconnect fixtures before completion
* preserve real ZIP writer between fault-injection cases
* stop terminal fixture timers between tests (55d7037, 554b9da)
* supply connected session state to transfer fixture

## 1.2.2 (2026-11-20)

### Continuous Integration

* validate Ferry MSIX packages before Store upload

## 1.2.1 (2026-11-19)

### Bug Fixes

* **ui:** fix footer wrapping, connect preload race, middle-click, and glass menu blur
* **ui:** fix footer wrapping, connect preload race, middle-click, and glass menu blur

## 1.2.0 (2026-11-19)

### Features

* **branding:** refresh the Ferry app icon

### Code Refactoring

* **branding:** slim the Ferry mast crossbar

## 1.1.0 (2026-11-19)

### Features

* add Arc UI motion system, responsive container polish, and glass skeleton shimmer

### Bug Fixes

* address security, reliability, and UI edge cases from repo audit
* protect file workflow targets and recover waiting states
* protect file workflow targets and recover waiting states
* revalidate resume stamps and preserve strict file permissions
* review symlink deletions in mirror sync
* show confirmed paths after interrupted sync
* **ui:** preserve horizontal trackpad scrolling in tab strips

## 1.0.1 (2026-11-19)

### Bug Fixes

* isolate Quick Connect visibility filters by SSH port
* preserve fractional bandwidth scheduling credit
* reclaim cancelled bandwidth reservations
* reclaim cancelled bandwidth reservations with FIFO scheduling
* reject premature updater stream closure and test write failures
* reject prematurely closed updater streams and enable write fault injection
* **ui:** persist Glass UI prefs across restarts and refine Glass tab bar
* **ui:** persist Glass UI prefs across restarts and refine Glass tab bar
* **ui:** protect newer UI edits from in-flight settings hydration

### Tests

* cover bandwidth cancellation and cap changes
* cover updater ENOSPC EACCES backpressure and premature close
* guard sustained bandwidth throughput and bounded catch-up

## 1.0.0 (2026-11-18)

### Features

* add Microsoft Store MSIX packaging and CI workflow

### Bug Fixes

* enforce non-zero MSIX major version for Store

### Miscellaneous Chores

* **ci:** remove obsolete Electron-to-Neutralino migration workflow

## 0.32.0 (2026-11-18)

### Features

* **ui:** redesign Ferry icon with minimalist Glassmorphism and dynamic favicon sync
* **ui:** redesign Ferry icon with minimalist Glassmorphism and dynamic favicon sync

### Bug Fixes

* harden SFTP close timeout, drop abort sync, and duplicate drop paths
* stream external drops, pipeline SFTP transfers, and honor local start path

## 0.31.0 (2026-11-18)

### Features

* Fix/log window readiness & new ui
* **ui:** implement Modern Glass UI redesign and enhance dock/pane bars

### Bug Fixes

* **tail:** harden log window readiness, lifecycle, and dock UI

### Documentation

* add session handoff for Phase 2 glassmorphism UI implementation planning
* **design:** add component patterns, feature switch, and discovery toast spec
* **design:** add glassmorphism CSS tokens and Light/Dark recipes
* **design:** add modern typography system spec with Plus Jakarta Sans and JetBrains Mono
* **design:** add root DESIGN.md agent entrypoint and design system index
* **design:** add visual direction and Gałęziowski glassmorphism study
* **design:** resolve final review findings across styling, typography, and component patterns

## 0.30.1 (2026-11-18)

### Bug Fixes

* **release:** harden NSIS process cleanup, packaging, and update manifest verification
* **update-ui:** guard update restarts, surface errors, and harden store state
* **update:** harden auto-update lifecycle, UI, and release verification
* **update:** harden sidecar updater lifecycle, security, and shutdown handoff

## 0.30.0 (2026-11-18)

### Features

* add file visibility filter popover, counts, and pattern helper UI
* add glob visibility filter engine and filename pattern helper
* add per-connection file visibility filter store and persistence
* Feat/file visibility filters
* Feat/terminal predictive echo
* **sites:** click selects a saved site, double-click or Enter connects
* **sites:** harden connection lifecycle, dialogs, and WCAG 2.2 AA UX
* **sites:** redesign site details panel and fix connecting indicators
* **terminal:** add buffer reconciliation and password safety gates to TerminalEchoPredictor
* **terminal:** add core TerminalEchoPredictor state machine
* **terminal:** add predictive local echo setting and toggle
* **terminal:** integrate Mosh-style predictive local echo into terminal stream

### Bug Fixes

* **files:** replace RegExp glob matcher with bounded-cost iterative matcher
* scope bulk delete and range selection to visible filtered entries
* scope Command Palette and pane keyboard actions to visible selected entries
* **terminal:** await prediction flush before fit and re-arm early underline timer
* **terminal:** clear awaitingNewlineConfirm after deferred-wrap command newline
* **terminal:** defer predictions mid-escape, restore erased line suffixes, and preserve SGR attributes
* **terminal:** guard predictive echo callbacks across disable and shell restart
* **terminal:** handle combined backspace chunks, chunked enter, and wrap edge cases in TerminalEchoPredictor
* **terminal:** handle saturated scrollback and retyped erased prefixes in predictive echo
* **terminal:** preserve multibyte UTF-8 stream decoding across predictive echo byte chunks

### Documentation

* document file visibility filters and common glob patterns
* note sites list select-vs-connect convention in PROJECT_MAP
* **terminal:** add predictive local echo design spec and implementation plan

## 0.29.1 (2026-11-17)

### Performance Improvements

* **terminal:** reduce keystroke echo latency 3.47x and double bulk throughput

## 0.29.0 (2026-11-17)

### Features

* refine UI with minimalist HIG design tokens, dock, explorer, and monitor polish

## 0.28.1 (2026-11-16)

### Bug Fixes

* polish right-dock tabs, symlink truncation, breadcrumb a11y, and reconnect banner

## 0.28.0 (2026-11-16)

### Features

* add Ctrl+backtick terminal toggle, dock tooltips, and right-split dock layout
* add session tab context menu with disconnect, reconnect, duplicate, and close others
* display inline symlink targets and broken badge in file rows
* Feat/p3 power user enhancements

### Bug Fixes

* catch tab context menu reconnect rejections and polish review findings
* focus F2 rename input reliably and add Quick Connect reconnect banner

## 0.27.1 (2026-11-16)

### Bug Fixes

* default to full location paths with shorten toggle and clean accent picker layout

## 0.27.0 (2026-11-16)

### Features

* save active Quick Connect session as site and add recent connections dropdown

### Bug Fixes

* add inline port validation and aria-invalid across port fields
* collapse middle breadcrumb segments and wrap long fingerprint errors
* disable preview actions on error, loading, and broken symlinks
* Fix/p2 ux polish and a11y
* improve color picker accessibility, modal close labels, and checkbox shape
* offset toaster above bottom dock and suppress benign ResizeObserver loop errors
* polish hex error state, dropdown close focus, and breadcrumb edge cases

## 0.26.1 (2026-11-15)

### Bug Fixes

* accept scope on bookmarks:create and enable remote bookmarks for quick connect
* auto-refresh destination pane after transfers without losing selection or scroll
* raise muted and dimmed text contrast to WCAG AA in light and dark themes
* render privacy policy and terms markdown as semantic HTML with safe external links
* surface error toast and alert banner on failed mkdir and touch

## 0.26.0 (2026-11-14)

### Features

* Activity dock tab — live progress for every long-running operation
* add log tail overview rail and dock tab controls
* add terminal font and color scheme selection
* add terminal font and color scheme selection
* add zebra striping and directory bolding to file browser rows
* add zebra striping to process monitor rows
* built-in editor improvements, pane resizing, and ui polishing
* calm file list with short dates, row density, and joined title/tab bars
* complete Neutralino cutover and automatic Electron migration
* complete Neutralino cutover and automatic Electron migration
* confirm host key fingerprint on first connect
* connection progress dialog & Happy Eyeballs speed enhancement
* download to active workspace and prevent silent overwrites
* Enhancements of monitoring and logs tailing
* files-first layout with collapsed dock and active pane highlight
* **files:** confirm before deleting folders (and file trash-button/context-menu deletes)
* hide jump host and proxy fields behind progressive disclosure in Add Site dialog
* include P2/P3 UX refinements in release notes
* introduce consistent responsive motion for dock and files
* **logs:** enhance tail log viewer with virtual scrolling, color tracking, and in-log search
* migrate desktop host to Neutralinojs with Node sidecar
* migrate desktop host to Neutralinojs with Node sidecar
* Monitor dock tab — remote CPU/memory/load resource monitor
* **monitor:** storage usage, top-processes table, resizable dock
* native OS window frame, Win11 caption sync, and unclipped toolbars
* native OS window frame, Win11 caption sync, and unclipped toolbars
* polished motion for dock, folders, and tabs
* redesign settings dialog with sidebar tabs
* redesign settings dialog with sidebar tabs
* richer transfer conflict dialog and F5 copy
* **security:** harden main-process against Electron checklist gaps
* **sites:** add bulk select and delete for saved sites
* **tail:** enhance UI/UX, formatting, contrast, and controls for live log tail
* **ui:** enhance UI/UX across session manager, shell chrome, file browser, and bottom dock
* **update:** enhance auto-update with manual checks, progress tracking, and settings
* **ux:** multi-agent UX polish, site export, port validation, and deletion safety
* v0.9.0 — compress-to-zip, bandwidth limit, tab persistence, theme, command palette
* WinSCP-parity gap review — 13 features (v0.13.0)

### Bug Fixes

* abort in-flight connection when the user cancels or closes the tab
* accessibility baseline (labels, contrast, reduced motion)
* add transactional NSIS rollback, custom-dir discovery, and PE icon check
* address code review findings for fast remote browsing
* address final review findings on ui-polish branch
* address PR #45 review findings for updater, release workflow, drop cleanup, and SSH/SFTP smoke parity
* address review findings (host-key bypass, prompt timeout, safe edit saves, conflict rename)
* align monitor history getter with compact CPU samples
* avoid terminal layout squeeze during dock transitions
* **build:** point auto-update feed at real GitHub repo
* close proxy socket and early-cancel leaks, validate terminal send payloads
* confirm single-file delete, cancel rename and path edit on blur
* correct migration process helper template literals
* correctly detect missing public release tags
* detect remote changes and save edits atomically
* **dnd:** resolve dropped-file paths via webUtils for Electron 43
* ensure Neutralino installers are built and recover failed releases
* ensure Neutralino installers are built and recover failed releases
* exclude Node release tests from Vitest
* file list readable at any pane width
* fix Neutralino window maximize, titlebar drag, and bottom dock resize
* fix Neutralino window maximize, titlebar drag, and bottom dock resize
* fix URL pathname matching and cleanup in E2E migration script
* harden crash-safe NSIS rollback, HKLM discovery, and real Electron E2E suite
* harden window bounds, updater timeouts, async dialogs, and store search perf
* harden window bounds, updater timeouts, async dialogs, and store/search perf
* keep migration update server responsive during UI automation
* keep terminal search compatible with optional log highlight keywords
* keyboard focus and selection visibility in file panes
* Live tail log navigation and immediate output (Ticket #2)
* measure maximized dock height from parent bounds
* migrate Ferry auto-update feed to public release repository
* Milestone 2 pilot-hardening — bug fixes, test coverage, Open Edits UI
* plain-language connection errors and persistent error toasts
* preserve rollback backups and gate real Electron migration on isolated Windows runner
* preserve smooth site-tab exit layout
* prevent app crash on unhandled ssh client error events
* prevent false-negative Electron migration release failures
* prevent remote command injection in compress/extract via crafted filenames
* publish latest.yml so auto-update actually works, prep dormant SignPath signing
* recognize Windows 8.3 process paths in migration release gate
* **release:** auto-publish releases with generated changelog notes
* **release:** push git tag before electron-builder publish
* resolve critical and high-priority code review findings
* resolve PR #45 blockers for Neutralino sidecar build, security, updater, drop, and CI smoke
* **security:** allow clipboard-write through the permission handler
* show window on load failure and init updater before manual use
* single instance, no blank-window freeze, safer update install
* single instance, no blank-window freeze, safer update install
* **sites:** batch import into one refetch and avoid duplicate re-creates
* **sites:** stop WinSCP import self-recursion producing duplicated names
* synchronize and verify public Ferry releases
* **tail:** fail fast on permanent errors instead of retrying
* terminal keyboard interaction — focus, copy/paste, right-click
* type check
* **update:** resolve electron-updater CJS interop for autoUpdater export
* use GraphQL branchName when signing public releases

### Performance Improvements

* add in-memory SWR directory caching and optimistic navigation
* add remote exec directory listing parser and command generator
* add watermark flow control so shell floods no longer queue in IPC
* implement exec-first directory listing with SFTP fallback
* **main:** lazy-load ssh2 and archiver off the startup path
* optimize app startup time
* render terminal with WebGL and coalesce output into one IPC message per frame
* **renderer:** virtualize FileList with @tanstack/vue-virtual
* send terminal input and resize fire-and-forget, debounce resize, add ssh keepalive
* smooth live monitoring and log tail interactions
* wire hover prefetching and force refresh for remote directory navigation

### Documentation

* add 0.8.0 changelog entry for the file-op perf pass and injection fix
* add changelog entries for UI polish work
* add changelog entry for 0.11.0 security & performance hardening
* add CI/CD release engineering guide and architecture diagram
* add fast ssh remote browsing implementation plan
* add LICENSE, README, and package release metadata
* add real app screenshots to README
* add UX audit and record new conventions in PROJECT_MAP
* **changelog:** release v0.14.5
* correct PROJECT_MAP gotchas on the WinSCP import self-recursion bug
* correct PROJECT_MAP's permission-handler description, add clipboard gotcha
* document abortable connect and batched terminal output in PROJECT_MAP
* document motion invariants and align template formatting
* explain Release Please bot PR checks and token setup
* finalize v0.14.5 changelog
* finalize v0.14.6 changelog
* finalize v0.14.6 changelog
* finalize v0.14.7 changelog
* finalize v0.14.8 changelog
* finalize v0.14.9 changelog
* update changelog for perf improvements
* update changelog for ssh client error fix
* update PROJECT_MAP for round-6 (Activity/Monitor dock, terminal fix, UI pass)
* write handoff.md for the security & performance hardening session

### Styles

* visual hierarchy pass — separate chrome from content, sharpen selection

### Miscellaneous Chores

* bump version to 0.14.6
* **deps:** upgrade Electron v30 -&gt; v43 and modernize build toolchain
* **main:** release ferry 0.15.0
* **main:** release ferry 0.15.0
* **main:** release ferry 0.15.1
* **main:** release ferry 0.15.1
* **main:** release ferry 0.16.0
* **main:** release ferry 0.16.0
* **main:** release ferry 0.16.1
* **main:** release ferry 0.16.1
* **main:** release ferry 0.17.0
* **main:** release ferry 0.17.0
* **main:** release ferry 0.18.0
* **main:** release ferry 0.18.0
* **main:** release ferry 0.18.1
* **main:** release ferry 0.18.1
* **main:** release ferry 0.18.2
* **main:** release ferry 0.18.2
* **main:** release ferry 0.18.3
* **main:** release ferry 0.18.3
* **main:** release ferry 0.18.4
* **main:** release ferry 0.18.4
* **main:** release ferry 0.19.0
* **main:** release ferry 0.19.1
* **main:** release ferry 0.19.1
* **main:** release ferry 0.19.2
* **main:** release ferry 0.19.2
* **main:** release ferry 0.20.0
* **main:** release ferry 0.20.0
* **main:** release ferry 0.21.0
* **main:** release ferry 0.21.0
* **main:** release ferry 0.22.0
* **main:** release ferry 0.22.0
* **main:** release ferry 0.23.0
* **main:** release ferry 0.23.0
* **main:** release ferry 0.23.1
* **main:** release ferry 0.23.1
* **main:** release ferry 0.24.0
* **main:** release ferry 0.24.0
* **main:** release ferry 0.24.1
* **main:** release ferry 0.24.1
* **main:** release ferry 0.24.2
* **main:** release ferry 0.24.2
* **main:** release ferry 0.25.0
* **main:** release ferry 0.25.0
* **release:** bump to 0.14.11 and guard CD pipeline against existing tags
* **release:** bump version to 0.14.2 [skip ci]
* **release:** bump version to 0.14.3 [skip ci]
* **release:** bump version to 0.14.4 [skip ci]
* **release:** bump version to 0.14.5 [skip ci]
* **release:** bump version to 0.14.6 [skip ci]
* start next development cycle
* start next development cycle
* start next development cycle
* start next development cycle
* start next development cycle
* start next development cycle
* start next development cycle

### Tests

* preserve installer rollback snapshot on restore failure
* stop migrated processes before uninstall verification
* validate Electron migration E2E script in PR CI

### Build System

* stop bundling renderer-only deps into packaged app

### Continuous Integration

* add typecheck/test CI and tag-triggered release workflow
* adopt release-please workflow and sync version to 0.14.15
* auto-tag on main and grant release job write perms
* enhance github actions workflow for atomic releases
* explicitly push lightweight tag
* fix github release 422 error by deferring api calls until after git push
* fix npm exit-handler crash on windows runners
* handle protected branch on main with PR fallback and tag resilience
* harden electron-builder packaging with cache, retry, and prebuilt ico
* run real Electron-to-Neutralino migration E2E for migration PRs

## 0.24.2 (2026-11-14)

### Bug Fixes

* fix Neutralino window maximize, titlebar drag, and bottom dock resize

## 0.24.1 (2026-11-14)

### Bug Fixes

* correct migration process helper template literals
* prevent false-negative Electron migration release failures
* recognize Windows 8.3 process paths in migration release gate

### Tests

* stop migrated processes before uninstall verification

### Continuous Integration

* run real Electron-to-Neutralino migration E2E for migration PRs

## 0.23.1 (2026-11-14)

### Bug Fixes

* ensure Neutralino installers are built and recover failed releases

## 0.22.0 (2026-11-13)

### Features

* introduce consistent responsive motion for dock and files
* polished motion for dock, folders, and tabs

### Bug Fixes

* avoid terminal layout squeeze during dock transitions
* preserve smooth site-tab exit layout

### Documentation

* document motion invariants and align template formatting

## 0.21.0 (2026-11-13)

### Features

* Enhancements of monitoring and logs tailing

### Bug Fixes

* align monitor history getter with compact CPU samples
* keep terminal search compatible with optional log highlight keywords

### Performance Improvements

* smooth live monitoring and log tail interactions

## 0.20.0 (2026-11-12)

### Features

* redesign settings dialog with sidebar tabs

## 0.19.2 (2026-11-12)

### Bug Fixes

* show window on load failure and init updater before manual use
* single instance, no blank-window freeze, safer update install

## 0.19.1 (2026-11-11)

### Documentation

* explain Release Please bot PR checks and token setup

## 0.19.0 (2026-11-11)

### Highlights

- **File browsing:** Compare local and remote folders, navigate back and forward, and toggle hidden files.
- **Transfers:** Pause and retry transfers with clearer progress and speed indicators.
- **Connections:** Import SSH configurations, back up saved sites, and use SSH keys or agents for quick connections.
- **Other improvements:** Expanded file permissions, log keyword highlighting, and better keyboard navigation.

## 0.18.4 (2026-11-11)

### Bug Fixes

* correctly detect missing public release tags

## 0.18.3 (2026-11-11)

### Bug Fixes

* exclude Node release tests from Vitest
* use GraphQL branchName when signing public releases

## v0.18.1 - 2026-11-11

- Moved future update delivery to the public `ferry-release` repository.
- Published a transition installer to both the existing and the new release feeds to preserve updates for current users.
- No user-facing SFTP workflow changes.

## v0.18.0 - 2026-11-11

- Added host key fingerprint confirmation when connecting to a new server.
- Improved file-transfer conflict handling and keyboard shortcuts.
- Improved file browser accessibility, feedback, and reliability.

Future releases are published here with Windows installers and update metadata.
