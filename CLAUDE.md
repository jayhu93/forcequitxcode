# CLAUDE.md — ForceQuitXcode

This file provides context for AI assistants working in this repository.

## Project Overview

**ForceQuitXcode** is a lightweight macOS menu bar utility that lets developers force-quit (and optionally restart) Xcode with a single click. It runs as a status bar app (no Dock icon), shows a popover panel with controls, and tracks how many times Xcode has been force-quit during the session.

## Repository Structure

```
forcequitxcode/
├── ForceQuitXcode/                  # All application source code
│   ├── AppDelegate.swift            # App entry point; manages status bar icon and popover
│   ├── MainViewController.swift     # Popover UI controller with action buttons
│   ├── ViewController.swift         # Unused placeholder — can be ignored
│   ├── EventMonitor.swift           # Utility: global mouse event monitor to close popover
│   ├── Base.lproj/
│   │   └── Main.storyboard          # UI layout (storyboard-based)
│   ├── Assets.xcassets/             # App icon and status bar icon assets
│   ├── Info.plist                   # Bundle metadata; sets LSUIElement=true (no Dock icon)
│   └── ForceQuitXcode.entitlements  # Disables App Sandbox for unrestricted process access
├── ForceQuitXcode.xcodeproj/        # Xcode project files (do not edit manually)
│   └── project.pbxproj              # Build configuration, targets, signing settings
└── README.md                        # Short project description with logo
```

## Language and Platform

- **Language:** Swift 4.0
- **Platform:** macOS 10.13 (High Sierra) and later
- **Frameworks:** Cocoa, AppKit, Foundation — no third-party dependencies
- **Build system:** Xcode native (no Makefile, no SPM, no CocoaPods)

## Building

Open `ForceQuitXcode.xcodeproj` in Xcode 9.3+ and build normally (`Cmd+B`). There are no scripts, no package installs, and no external tools required.

- **Debug:** Optimizations disabled (`-Onone`), testability enabled
- **Release:** Full optimizations (`-O`), whole-module compilation

## Testing

There is no test suite. The scheme has a test action defined but no test targets or test files exist. Do not add placeholder tests; if tests are introduced, create them in a new `ForceQuitXcodeTests/` group.

## Architecture

The app follows a simple MVC pattern:

| File | Role |
|---|---|
| `AppDelegate.swift` | Application lifecycle, status bar item setup, popover toggle, event monitor lifecycle |
| `MainViewController.swift` | UI controller: force-quit, force-restart, and quit actions; counter display |
| `EventMonitor.swift` | Generic wrapper around `NSEvent.addGlobalMonitorForEvents` — used to dismiss the popover on outside clicks |

### Key Flows

**App launch:**
1. `@NSApplicationMain` triggers `AppDelegate.applicationDidFinishLaunching`
2. A `NSStatusBar` status item is created with a custom button image
3. An `NSPopover` is created and backed by `MainViewController`
4. A global `EventMonitor` is set up to close the popover on outside clicks

**Force quit Xcode:**
1. `MainViewController.forceQuit()` is called (via IBAction)
2. Running applications are scanned via `NSWorkspace.shared.runningApplications`
3. The process with bundle ID `com.apple.dt.Xcode` is terminated
4. A session counter is incremented and displayed

**Force restart Xcode:**
1. Same termination as above
2. Then `NSWorkspace.shared.launchApplication("/Applications/Xcode.app")` is called

## Code Conventions

- **Naming:** PascalCase for types/files, camelCase for methods and variables
- **Memory management:** Use `[weak self]` in closures (already done in event monitor handler)
- **Optional unwrapping:** Prefer `if let` over force-unwrap; the existing `as! MainViewController` cast is acceptable since it is guaranteed by the storyboard
- **IBAction methods:** Annotated with `@objc` and `@IBAction`; connected via storyboard — do not rename without updating storyboard connections
- **Storyboard connections:** UI wiring lives in `Main.storyboard`; adding new outlets/actions requires opening the storyboard in Xcode

### Known Issues (pre-existing, do not "fix" without intent)

- `eventMonnitor` (double `n`) is a typo in `AppDelegate.swift` — matches existing usage throughout the file; fix only if refactoring that property
- `ViewController.swift` is empty and unused

## Configuration Details

| Setting | Value |
|---|---|
| Bundle ID | `com.jayhu93.ForceQuitXcode` (set in project) |
| `LSUIElement` | `true` — app runs in menu bar only, no Dock icon |
| App Sandbox | **Disabled** — required to terminate arbitrary processes |
| Deployment target | macOS 10.13 |
| Swift version | 4.0 |
| Signing team | C7L7KU246T (automatic) |

The app intentionally has no sandbox because it needs `NSWorkspace` to list and terminate running applications. Do not re-enable the sandbox without implementing an alternative approach.

## CI/CD

There is no CI/CD pipeline. No GitHub Actions workflows exist. All builds and releases are done manually through Xcode.

## Git Workflow

- Main branch: `master`
- Feature/AI branches follow the pattern: `claude/<description>-<id>`
- Commit messages are short and descriptive (see git log for style)
- There are no pre-commit hooks or linters configured
