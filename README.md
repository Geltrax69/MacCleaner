# MacCleaner

> ## Status: 🟢 System tab built, CI green — on-Mac run still unverified
>
> <progress value="90" max="100"></progress>
> **Progress: 90%** — The System tab (full task manager) is built and CI is
> green; the namesake Clean tab is still a placeholder and the app has never
> been launched on a real Mac yet (see [Screenshots](#screenshots)).

<p align="center">
  <img src="banner.webp" alt="MacCleaner banner artwork" width="100%" />
</p>

<p align="center"><em>Illustrative banner artwork — not a screenshot. The numbers
and panels in it are invented; real screenshots are pending a Mac build.</em></p>

[![Swift](https://img.shields.io/badge/Swift-5.9-orange.svg)](https://swift.org)
[![macOS](https://img.shields.io/badge/macOS-13%2B-black.svg)](https://developer.apple.com/macos/)
[![CI](https://github.com/Geltrax69/mac_TaskManager/actions/workflows/ci.yml/badge.svg)](https://github.com/Geltrax69/mac_TaskManager/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## What it is

A native macOS utility app (SwiftUI, macOS 13+, project generated with
[XcodeGen](https://github.com/yonaskolb/XcodeGen)). Its flagship feature is a
**System tab** — a Task Manager / Activity Monitor-style process and resource
manager built directly into the app using only native macOS APIs (`sysctl`,
`libproc`, Mach). No shelling out, no mock data: every number comes from the
OS, and anything the OS won't report is shown as "—", never a fabricated zero.

The app's other half, the **Clean** (storage cleaning) tab, is currently a
placeholder screen — the name is aspirational until that work lands.

## Features

**Resource dashboard** (auto-refreshing)
- RAM: total / used / available / usage %, with an animated meter; swap is
  reported separately and never mixed into physical RAM
- CPU: overall utilization, logical + physical core counts, frequency when
  the OS reports it (Apple Silicon reports 0 → shown as "—")
- Processes: total running, applications (`.app` bundles) vs background

**Process table**
- Columns: Process, PID, CPU %, Memory, Mem %, Status, User, Path, Actions
- Native sorting (default: memory descending), instant search across
  name / PID / path / user (⌘F)
- Top-5 memory consumers strip — tapping one selects it in the table
- Per-row actions menu and full right-click context menu: View Details,
  Copy PID / Name / Path, Open File Location, Terminate…, Force Kill…
- Refresh controls: manual (⌘R), auto-refresh toggle, 0.5 / 1 / 2 / 5 s
  intervals
- Loading, empty, and no-match states

**Process details inspector**
- Name, PID, parent PID, CPU, memory, status, user, start time, thread
  count, nice value, architecture, executable path, command line, and
  clickable parent + children

**Safe termination**
- Graceful quit via `NSRunningApplication.terminate()` for GUI apps,
  `SIGTERM` otherwise; `SIGKILL` for force kill
- Confirmation dialogs before anything destructive
- Success is only reported after the OS confirms the process exited
  (`kill(pid, 0)` polling)
- Protected processes (PID 0/1, other users' processes, MacCleaner itself)
  can't be terminated from the UI; permission failures explain themselves

Per-process CPU % is derived from `pti_total_user` / `pti_total_system`
deltas: 100% = one fully-used core, so multithreaded processes can exceed
100%, matching Activity Monitor.

## Screenshots

> 📸 **Placeholder — screenshots pending a Mac build.**
>
> No real screenshots exist yet. This project is developed in a Linux VM
> with no Swift toolchain, so the app has been compiled and tested only on
> GitHub's macOS CI runners and has never been launched or captured on a
> real Mac. The banner at the top is artwork, not the app.
>
> Wanted once it's run on a Mac: the System tab (resource cards +
> top-memory strip + process table), the details inspector, and the
> terminate confirmation dialog. Tracked in
> [issue #2](https://github.com/Geltrax69/mac_TaskManager/issues/2).

## Architecture

```
MacCleaner/
├── App/            # MacCleanerApp, ContentView (Clean + System tabs)
├── Models/         # ProcessSnapshot, MemoryInfo, CPUInfo, SystemSnapshot
├── Services/
│   ├── SystemMonitor.swift      # OS abstraction protocol + MonitorError
│   ├── MacOSSystemMonitor.swift # macOS implementation (sysctl/libproc/Mach)
│   └── FormatUtils.swift        # ByteCountFormatter / percent helpers
├── ViewModels/     # SystemViewModel (refresh loop, selection, termination flow)
├── Views/
│   ├── CleanTabView.swift       # placeholder — storage cleaning goes here
│   ├── Color+TertiaryLabel.swift
│   └── System/     # Tab, resource cards, process table, inspector, top-memory strip
├── Resources/      # Assets.xcassets
└── Info.plist
MacCleanerTests/    # XCTest: formatting, search/sort, validation, memory math
.github/workflows/  # CI: xcodegen → build → test on macos-15
project.yml         # XcodeGen spec — the .xcodeproj is generated, not checked in
```

The UI talks only to the `SystemMonitor` protocol
(`sampleSystem`, `processDetails`, `terminate`, `forceKill`,
`openFileLocation`). `MacOSSystemMonitor` is the one implementation today;
a Windows or Linux process manager would slot in behind the same interface
without touching the views. `SystemViewModel` owns the refresh loop,
selection, and the terminate → confirm → verify-exit flow.

Native APIs used on macOS: `sysctl(KERN_PROC)` process enumeration,
`proc_pidinfo(PROC_PIDTASKINFO / PROC_PIDTBSDINFO / PROC_PIDARCHINFO)`,
`proc_pidpath`, `KERN_PROCARGS2` command lines, `host_statistics64` memory,
`host_processor_info` CPU load, `vm.swapusage`, `kill(2)`.

## Tech stack

| Area        | Choice |
|-------------|--------|
| Language    | Swift 5.9 |
| UI          | SwiftUI (macOS 13+) |
| Project     | XcodeGen (`project.yml`) — no checked-in `.xcodeproj` |
| Native APIs | `sysctl(KERN_PROC)`, `proc_pidinfo`, `proc_pidpath`, `host_statistics64`, `host_processor_info`, `kill(2)` |
| Testing     | XCTest — 23 tests in `FormatUtilsTests`, `ProcessQueryTests`, `MonitorValidationTests` |
| CI          | GitHub Actions on `macos-15`: install xcodegen → generate → build → test |

## Build & run

Requires a Mac with macOS 13+ and Xcode 15+, plus
[XcodeGen](https://github.com/yonaskolb/XcodeGen):

```sh
git clone https://github.com/Geltrax69/mac_TaskManager.git
cd mac_TaskManager
brew install xcodegen
xcodegen generate
open MacCleaner.xcodeproj
```

Then build & run with ⌘R. Tests: ⌘U in Xcode, or from the command line:

```sh
xcodebuild -scheme MacCleaner -destination 'platform=macOS' test
```

CI (`.github/workflows/ci.yml`) runs the same generate → build → test
sequence on a `macos-15` runner for every push and pull request.

### Unsigned app / Gatekeeper caveat

MacCleaner is **not code-signed with a Developer ID and not notarized**, and
no prebuilt release is published — building from source (above) is the way
to run it, and a locally built app launches normally. If a built `.app` is
ever downloaded from the internet instead, macOS Gatekeeper will block it
on first launch ("Apple could not verify…"); the standard workaround is
right-click → **Open**, or **System Settings → Privacy & Security →
Open Anyway**. Only do that for a build you trust.

## Verification status

- ✅ **Build + test on CI** — GitHub Actions on `macos-15` compiles the app
  and runs the 23 XCTest cases green (see the CI badge above for the
  current state).
- ✅ **Feature claims code-verified** — every feature listed above was
  checked against the Swift sources; there are no TODOs/stubs in the System
  tab code.
- ⚠️ **Never launched on a real Mac** — development happens in a Linux VM
  with no Swift toolchain. Visual feel, real CPU/RAM plausibility against
  Activity Monitor, and terminate/force-kill behaviour still need an on-Mac
  smoke test (checklist in
  [issue #2](https://github.com/Geltrax69/mac_TaskManager/issues/2)).

## Roadmap

- [ ] **Clean tab for real** — the app is named MacCleaner but storage
  cleaning is a placeholder; add caches/logs/large-file scanning via
  `FileManager` enumeration.
- [ ] **On-Mac smoke test + screenshots** — see
  [issue #2](https://github.com/Geltrax69/mac_TaskManager/issues/2).
- [ ] **Network usage column** — per-process I/O counters.
- [ ] **Menu-bar companion** — lightweight CPU/RAM glance using the same
  `SystemMonitor` protocol.
- [ ] **Kill audit log** — record terminate/force-kill actions with
  timestamps in case a user kills the wrong process.
- [ ] **Release build** — unsigned `.app` zip on GitHub Releases (with the
  Gatekeeper instructions above), signing/notarization if it grows.

## Licence

[MIT](LICENSE) © 2026 Geltrax.
