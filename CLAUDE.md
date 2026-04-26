<!-- GSD:project-start source:PROJECT.md -->
## Project

**focus-mac**

A macOS menubar app for dual-Mac setups that uses a software KVM (Deskflow). It tells you, at a glance, which Mac is currently receiving your keyboard and trackpad input — eliminating the "I just typed into the wrong Mac" moment when you're looking at one screen but the input is going to another.

Built for the author's own Mac Mini + MacBook Pro setup, released as a public open-source tool for anyone with a similar workflow.

**Core Value:** **Instant, glanceable certainty about which Mac is currently receiving keyboard/trackpad input.** If everything else fails — fancy UI, multi-Mac install, notifications — the menubar must always show the correct active Mac.

### Constraints

- **Tech stack**: macOS-native (SwiftUI + AppKit where needed). No Electron / no web wrapper. — Reason: menubar UX, low resource use, portfolio signal.
- **Minimum macOS**: 13 Ventura or later (TBD in research). — Reason: `MenuBarExtra` API maturity.
- **Code signing**: Open-source project, no paid Apple Developer ID required initially → adhoc signing acceptable. — Reason: zero-cost distribution; users handle quarantine themselves.
- **Dependencies**: No paid services. SwiftPM only. No Sparkle initially (manual updates fine for v1).
- **Privacy**: All state local. No telemetry, no network calls except optional update check.
- **License**: MIT (typical portfolio default; revisit if needed).
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->
## Technology Stack

## Recommended Stack
### Core Technologies
| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Swift | 6.0 | Primary language | Structured concurrency (async/await, actors) eliminates threading bugs in file-tail loop; strict sendability catches races at compile time |
| SwiftUI `MenuBarExtra` | macOS 13+ (SwiftUI 4) | Menubar scene host | Declarative, no AppDelegate boilerplate; `.window` style allows any SwiftUI view — not just menu items. Use `.menuBarExtraStyle(.window)` for the pop-over panel |
| AppKit `NSStatusItem` | macOS 10+, used via MenuBarExtraAccess escape hatch | Underlying status item access | Required when you need programmatic show/hide control or want to inspect button state — MenuBarExtraAccess surfaces this without forking to pure AppKit |
| `ServiceManagement` (`SMAppService`) | macOS 13+ | Login-item registration | Apple's modern replacement for launchd plists and the deprecated `SMLoginItemSetEnabled`. Call `SMAppService.mainApp.register()` — one line, no helper bundle |
| Network.framework (`NWBrowser` / `NWListener`) | macOS 12+ (usable on 13+) | Optional Bonjour heartbeat channel | Zero-dependency, built-in; allows the server-side app to broadcast its current active-screen state to any future client-side companion app |
| `DispatchSource` (DISPATCH_SOURCE_TYPE_VNODE) | macOS 10+ | Deskflow log-file tail | Built into Darwin GCD; watches the log file for appends and parses "entering screen" / "leaving screen" lines — no external library needed for the primary detection path |
### Supporting Libraries
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| [MenuBarExtraAccess](https://github.com/orchetect/MenuBarExtraAccess) | 1.3.0 (Feb 2026) | Programmatic show/hide of `MenuBarExtra` via `Bool` binding; exposes `NSStatusItem` | Use immediately — needed to toggle the panel open/close from code and to customize the button beyond what SwiftUI allows. macOS App Store compatible (no private APIs) |
| [KeyboardShortcuts](https://github.com/sindresorhus/KeyboardShortcuts) | 2.4.0 (Sep 2025) | User-configurable global hotkey (e.g. "show which Mac is active") | Add once the base detection works. Fully sandboxed, SwiftPM-native, includes a ready-made SwiftUI recorder view |
| [LaunchAtLogin-Modern](https://github.com/sindresorhus/LaunchAtLogin-Modern) | 1.1.0 (Dec 2023) | Thin wrapper around `SMAppService.mainApp` with a bundled `LaunchAtLogin.Toggle` SwiftUI view | Use this instead of calling `SMAppService` directly — the toggle view + status reading is already done. macOS 13+ only |
| [Defaults](https://github.com/sindresorhus/Defaults) | 9.0.8 (Mar 2026) | Type-safe `UserDefaults` with SwiftUI `@Default` property wrapper | Use for all persistent settings (machine names, icon style, notification prefs). Far cleaner than raw `@AppStorage`; supports `Codable` types |
| [create-dmg](https://github.com/sindresorhus/create-dmg) | 8.1.0 (Mar 2026) | Generates a polished, correctly-laid-out DMG for distribution | Run once as a CI step; handles background image, icon positions, and the Applications symlink. Pass `--no-code-sign` for adhoc-only builds |
### Development Tools
| Tool | Purpose | Notes |
|------|---------|-------|
| Xcode 16+ | IDE, compiler, code signing | Required for Swift 6 strict concurrency. Do not use Xcode 15 — `MenuBarExtra` had animation bugs that were fixed in Xcode 16 / macOS 14 SDK |
| Swift Package Manager (built-in) | Dependency management | All dependencies above are SwiftPM-native. Do not add CocoaPods or Carthage |
| `codesign -s -` | Adhoc signing | Run after `xcodebuild archive`. The `-s -` flag applies an adhoc identity. Produces a working binary on any Mac once the user clears quarantine once |
| `xattr -cr FocusMac.app` | User-side quarantine removal | This is what users paste into Terminal after downloading. **Do not use `xattr -dr`** (recursive flag differs) — document `xattr -cr` in the README |
| GitHub Actions (macOS runner) | CI: build, sign, package DMG | Free for public repos. Use `macos-15` runner to get Xcode 16 |
## macOS Minimum Deployment Target: Use macOS 13
| API | Introduced | Notes |
|-----|-----------|-------|
| `MenuBarExtra` scene | macOS 13 | The entire SwiftUI menubar approach. Cannot backport. |
| `SMAppService.mainApp.register()` | macOS 13 | The modern login-item API. Cannot backport without a helper bundle. |
| `LaunchAtLogin-Modern` | macOS 13 | Requires 13 by design. |
| `openSettings` environment action | **macOS 14 only** | Needed to open a Settings window from MenuBarExtra. If targeting 13, use the hidden-window workaround (see Patterns section). |
| `foregroundStyle` on `Text` | macOS 14 | Use `foregroundColor` on 13; needs `#available` guard if you support both. |
| `NWBrowser` / `NWListener` | macOS 12 | Fine on 13+. |
## MenuBarExtra vs NSStatusItem — Decision
| Criterion | `MenuBarExtra` | Pure `NSStatusItem` |
|-----------|---------------|---------------------|
| Code volume | ~10 lines to get a panel | ~80 lines of AppDelegate wiring |
| SwiftUI native | Yes — full SwiftUI view tree | No — must bridge via NSHostingView |
| Programmatic show/hide | Not built-in (use MenuBarExtraAccess) | Native |
| Menu style popup | Blocks run loop while open (known bug) | Fine |
| Window style popup | Recommended for this app | Same via NSHostingView |
| macOS HIG compliance | Automatic | Manual |
| Confidence | **High** | Only choose if MenuBarExtraAccess falls short |
## Login-Item Registration: Use `LaunchAtLogin-Modern`
- A `LaunchAtLogin.Toggle` SwiftUI view (drop-in for a settings panel)
- Correct status-reading (reads from OS, not stored bool)
- macOS 13+ target matching this project
## Deskflow Focus Detection: Log Tailing (Primary)
## Distribution: Adhoc Signing + GitHub Releases (v1)
### DMG Creation
# Build and archive
# Export app bundle
# Adhoc sign
# Create DMG
# Produces: FocusMac 1.0.0.dmg
### Homebrew Cask (v1.1 or later)
- **v1 cannot be submitted to `homebrew-cask`** without a paid Apple Developer ID ($99/year).
- **For v1:** ship as a GitHub Release DMG with manual install instructions.
- **For v1.1:** if the project gains traction, consider applying for the [Apple Developer Program](https://developer.apple.com/programs/). This unlocks notarization, Homebrew cask eligibility, and removes the Gatekeeper friction entirely.
# .homebrew-tap/Casks/focus-mac.rb
## Alternatives Considered
| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| `MenuBarExtra` + `MenuBarExtraAccess` | Pure `NSStatusItem` + `NSHostingView` | Only if you need >2 click targets on the status bar button, or pixel-perfect custom button rendering that SwiftUI cannot achieve |
| Log tailing via `DispatchSource` | Deskflow IPC / socket | When/if Deskflow publishes a stable IPC API (none exists as of v1.26.0) |
| Log tailing via `DispatchSource` | Process-watching (`NSWorkspace` events) | Unreliable — process doesn't restart on screen switch, only on connection change |
| `SMAppService` / `LaunchAtLogin-Modern` | Embedded launchd plist in `~/Library/LaunchAgents` | Only if you need a daemon that runs before login (not applicable here) |
| GitHub Releases DMG + tap | Mac App Store | MAS requires sandboxing, which conflicts with log-file access outside the sandbox; also requires paid membership. Explicitly out of scope per PROJECT.md |
| `Defaults` | Raw `UserDefaults` / `@AppStorage` | `@AppStorage` is fine for 1-2 simple values; use `Defaults` once you have ≥3 settings with non-primitive types |
| `create-dmg` (sindresorhus) | `create-dmg` (create-dmg/create-dmg shell script) | The shell script version is widely referenced but has fewer features. The Node.js version is actively maintained and produces better-looking results |
## What NOT to Use
| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `SMLoginItemSetEnabled` | Deprecated since macOS 13; removed in a future release | `SMAppService.mainApp.register()` or `LaunchAtLogin-Modern` |
| Launchd plist in `~/Library/LaunchAgents` (manual) | Requires a separate helper bundle, complex entitlements, fragile path management | `SMAppService` handles all of this |
| Sparkle (auto-updater) | Adds significant complexity and binary size; unnecessary for v1 where GitHub Releases are sufficient | Manual "check for update" linking to GitHub releases page |
| `NSUserNotification` | Deprecated since macOS 11, removed in 12 | `UserNotifications` framework (`UNUserNotificationCenter`) |
| `AXObserver` / Accessibility API for focus detection | Requires Accessibility permission grant per user; fragile across OS updates; wrong tool for KVM detection | Deskflow log tailing |
| `fluid-menu-bar-extra` (lfroms/FluidMenuBarExtra) | Abandoned repo; the active fork is `wadetregaskis/FluidMenuBarExtra` but still unofficial; `MenuBarExtraAccess` solves the same problems with a cleaner API | `MenuBarExtraAccess` |
| `LaunchAtLogin-Legacy` (sindresorhus) | Supports macOS 10.13+, uses old helper-bundle approach; much more complex | `LaunchAtLogin-Modern` (macOS 13+ target matches this project) |
| CocoaPods / Carthage | No SwiftPM-incompatible packages are needed; mixing package managers adds CI complexity | Swift Package Manager exclusively |
## Stack Patterns by Variant
- Present a first-run onboarding step: "Locate your Deskflow log file" with a file picker
- Store the resolved URL in `Defaults` as a security-scoped bookmark
- Fall back to the manual toggle hotkey automatically if no valid log path is configured
- Declare a 1×1pt hidden `Window` scene *before* the `Settings` scene in the `App` body
- Post a `NotificationCenter` notification from the menu action
- Observe it in the hidden window's `.onReceive`, then call `openSettings` from within that SwiftUI context
- This is the steipete.me workaround; confirmed working on macOS 13 as of early 2025
- Server side: `NWListener` advertising `_focusmac._tcp` with TXT record containing current active screen name
- Client side: `NWBrowser` discovering `_focusmac._tcp`, updating its own menubar from the TXT record
- No third-party networking library needed; all in Network.framework
- Requires `NSLocalNetworkUsageDescription` in Info.plist (macOS 14+ prompts for local network access)
- Provide a `Makefile` target or shell script in the repo: `make install` that clones, builds, adhoc-signs, and places the app — never quarantined because it was built locally, not downloaded
## Version Compatibility
| Package | macOS Requirement | Swift Requirement | Notes |
|---------|------------------|-------------------|-------|
| `MenuBarExtraAccess` 1.3.0 | macOS 13+ | Swift 5.7+ | Confirmed compatible with Swift 6 strict concurrency |
| `KeyboardShortcuts` 2.4.0 | macOS 11+ | Swift 5.9+ | Sandboxed; works fine with `LSUIElement = YES` |
| `LaunchAtLogin-Modern` 1.1.0 | macOS 13+ | Swift 5.9+ | Will not compile if deployment target < 13 |
| `Defaults` 9.0.8 | macOS 11+ | Swift 5.9+ | JSON-backed; survives app reinstalls cleanly |
| `create-dmg` 8.1.0 | Runs on macOS 12+ host | Node.js 20+ | CI-only tool; not bundled into app |
## Sources
- [orchetect/MenuBarExtraAccess GitHub](https://github.com/orchetect/MenuBarExtraAccess) — version 1.3.0 confirmed (Feb 2026)
- [sindresorhus/KeyboardShortcuts GitHub Releases](https://github.com/sindresorhus/KeyboardShortcuts/releases) — version 2.4.0 confirmed (Sep 2025)
- [sindresorhus/Defaults GitHub](https://github.com/sindresorhus/Defaults) — version 9.0.8 confirmed (Mar 2026)
- [sindresorhus/LaunchAtLogin-Modern GitHub](https://github.com/sindresorhus/LaunchAtLogin-Modern) — version 1.1.0, macOS 13+ requirement confirmed
- [sindresorhus/Settings GitHub](https://github.com/sindresorhus/Settings) — version 3.1.1 (May 2024)
- [sindresorhus/create-dmg GitHub Releases](https://github.com/sindresorhus/create-dmg/releases) — version 8.1.0 (Mar 2026)
- [steipete.me — Showing Settings from macOS Menu Bar Items (2025)](https://steipete.me/posts/2025/showing-settings-from-macos-menu-bar-items) — openSettings workaround for macOS 13, hidden window pattern
- [nilcoalescing.com — Build a macOS menu bar utility in SwiftUI](https://nilcoalescing.com/blog/BuildAMacOSMenuBarUtilityInSwiftUI/) — MenuBarExtra `.window` style recommendation
- [Homebrew/homebrew-cask — Acceptable Casks docs](https://docs.brew.sh/Acceptable-Casks) — signing/notarization now required; deadline September 2026
- [Homebrew — Deprecation of --no-quarantine discussion](https://github.com/orgs/Homebrew/discussions/6537) — quarantine handling for casks
- [wiki.hacks.guide — Open unsigned apps on Sequoia](https://wiki.hacks.guide/wiki/Open_unsigned_applications_on_macOS_Sequoia_and_newer) — `xattr -cr` path confirmed; "Open Anyway" in System Settings confirmed
- [Apple Developer Docs — SMAppService](https://developer.apple.com/documentation/servicemanagement/smappservice) — macOS 13 introduction confirmed
- [Apple Developer Docs — NWBrowser.Descriptor.bonjour](https://developer.apple.com/documentation/network/nwbrowser/descriptor-swift.enum/bonjour(type:domain:)/) — Network.framework Bonjour API
- [deskflow/deskflow GitHub issues](https://github.com/deskflow/deskflow) — log messages "entering screen" / "leaving screen" / "switch from X to Y" confirmed from issue reports
- [rsms/macos-distribution gist](https://gist.github.com/rsms/929c9c2fec231f0cf843a1a746a416f5) — adhoc signing UX: "developer cannot be verified" dialog, right-click Open workaround
- [Hackaday — macOS Sequoia 15.1 forces signing (Nov 2024)](https://hackaday.com/2024/11/01/apple-forces-the-signing-of-applications-in-macos-sequoia-15-1/) — Control-click bypass removed in 15
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->



<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
