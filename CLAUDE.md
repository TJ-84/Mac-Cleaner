# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## What this project is

**Mac Clean** is an open-source macOS cleanup / optimization / malware-scanning app — a free
alternative to CleanMyMac, written in **Swift 6 + SwiftUI** and built with **Swift Package Manager**.
Minimum target is **macOS 14 (Sonoma)**. Single external dependency: **GRDB.swift** (SQLite).

License: **BSD 3-Clause** (`LICENSE`). Primary author: Iliya.

## Repository layout

```
Sources/
├── MacClean/            # Main SwiftUI app
│   ├── App/             # MacCleanApp (@main), AppState, ContentView
│   ├── Core/
│   │   ├── Scanner/     # FileTreeScanner, TargetedScanner, ScanCoordinator (ScanModule protocol)
│   │   ├── Cleaner/     # CleaningEngine, SafetyGuard   <-- all deletion lives here
│   │   ├── Cache/       # Database.swift (GRDB/SQLite)
│   │   └── FSMonitor/   # FSEventMonitor
│   ├── Modules/         # One folder per feature (SystemJunk, Malware, Duplicates, …)
│   ├── Views/           # SwiftUI views, grouped by area + Shared/ components
│   ├── ViewModels/      # @Observable view models
│   ├── Services/        # PermissionManager, XPCClient
│   └── Utilities/       # SuperEllipse, extensions
├── MacCleanKit/         # Shared library: Models (FileItem, ScanResult, ScanCategory, AppInfo),
│                        #   Constants (MCConstants), HelperProtocol, FileSizeFormatter
├── MacCleanHelper/      # Privileged root helper (XPC LaunchDaemon): HelperTool, HelperOperations
├── MacCleanMenu/        # Standalone menu-bar system monitor (SystemStatsCollector, NetworkMonitor)
└── MacCleanTestRunner/  # Hand-rolled test runner (not XCTest)

Tests/                   # MacCleanTests/, MacCleanKitTests/ (a couple of XCTest-style files)
scripts/                 # build-dmg.sh, install.sh, setup-homebrew-tap.sh
Casks/                   # Homebrew cask formula
.github/workflows/       # ci.yml (build + test + secret/safety audit), release.yml (auto DMG release)
```

## Build / test / run

```bash
swift build                      # build (debug)
swift build -c release           # optimized build
swift run MacClean               # launch the main app (requires a macOS GUI host)
swift run MacCleanMenu           # launch the menu-bar monitor
swift run MacCleanTestRunner     # run the bundled test suite
bash scripts/build-dmg.sh        # package a (release) DMG
```

> These require a macOS toolchain (Xcode 16+ / Swift 6) and, for the apps, a macOS GUI host.
> They will **not** run in a Linux CI container or sandbox.

## Architecture notes

- **Modules are plugins.** Each feature conforms to the `ScanModule` protocol
  (`Core/Scanner/ScanCoordinator.swift`): `id`, `name`, `category`, `func scan() async`.
  `ScanCoordinator` / `AppState` register and orchestrate them. To add a feature, add a module,
  register it, and add a matching view — don't bolt logic onto existing modules.
- **Concurrency:** Swift 6 strict concurrency. Core engines (`FileTreeScanner`, `TargetedScanner`,
  `CleaningEngine`, `XPCClient`) are `actor`s; `SafetyGuard` is a `Sendable` struct. Keep new shared
  state `Sendable`.
- **Privilege boundary:** the app runs unprivileged. Root-only work goes through `XPCClient` →
  `MacCleanHelper`. The helper validates the caller and only accepts allowlisted paths/scripts.
  Never widen this boundary casually.

## Safety invariants — DO NOT BREAK THESE

This app deletes user files. Every change must preserve:

1. **All deletions go through `SafetyGuard` then `CleaningEngine`**
   (`Core/Cleaner/`). Never call `FileManager.removeItem` / `trashItem` directly from a module —
   route through `CleaningEngine.clean(items:mode:)`.
2. **Trash-first.** Default `CleanMode` is `.trash` (recoverable). `.permanent` must be explicit.
3. **Protected paths / prefixes** stay blocked (`/System`, `/usr`, `/bin`, `/sbin`, …), plus `..`
   traversal rejection and TOCTOU symlink re-resolution before delete.
4. **The 10,000-file per-operation cap** (`MCConstants.maxFilesPerOperation`) stays in place.
5. **Helper safety:** the root helper re-checks protected paths and only runs its fixed list of
   system tools / `periodic` scripts. Keep that allowlist tight.

## Known issues / gotchas (don't trust these as working)

Several pieces are scaffolded or buggy as of this writing — verify before relying on them:

- **`Package.swift`** has been malformed in the past (duplicated target blocks, `MacCleanKit`
  mis-typed as executable). Confirm a clean `swift build` before trusting the "tests passing" badges.
- **`MalwareModule`** is signature-by-name only (~18 hardcoded adware substrings) and has returned
  empty results in places — it is **not** a real malware scanner.
- **`HelperTool.verifyCallerSignature`** is a placeholder (`return pid > 0`, "allow all during
  development"). The XPC caller-validation must be implemented with a real code-signature/Team-ID
  check before shipping the privileged helper.
- **`MaintenanceModule.execute`** has duplicate `switch` cases; **`UpdaterModule`** is a stub.
- **`scripts/install.sh`** is `curl | bash` and strips the Gatekeeper quarantine flag.

## Conventions

- Match the surrounding Swift style (small focused files, `actor` for shared mutable state,
  `os.Logger` with `privacy:` annotations).
- The app is **network-free by design** (no telemetry/phone-home; the only outbound call is the
  stubbed Sparkle updater). Do not introduce outbound networking without an explicit request and a
  clear user-facing reason.
- Keep feature logic out of Views; Views drive ViewModels/modules.
