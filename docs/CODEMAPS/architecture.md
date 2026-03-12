<!-- Generated: 2026-03-12 | Files scanned: 18 | Token estimate: ~500 -->

# Architecture

## Overview
macOS desktop app (SwiftUI, Swift 5.0, macOS 12.3+) for changing application icons.
Single-window, ~1,250 LOC across 18 Swift source files.

## System Diagram
```
User
 └── ContentView (permission gate)
      ├── FullDiskPermision.shared → [prompt if denied]
      └── IconList (main UI) ← IconManager.shared
           ├── Search bar → MyQueryRequestController → Algolia API
           ├── App list ← LaunchPadManagerDBHelper (macOS LaunchPad DB)
           ├── ChangeView (icon picker sheet)
           │    ├── Tab: macOSicons → ImageView (remote preview)
           │    └── Tab: Local → LocalImageView (file picker)
           └── Context menu → IconManager.setIcon()
                └── fileicon binary (via sudo shell script)
```

## Permission Flow
1. App launch → `FullDiskPermision.shared.checkPermission()`
2. If denied → `FullDiskPermision` view with instructions
3. If granted → `IconList` displayed

## Icon Set Flow
1. User selects icon (remote URL or local file)
2. `IconManager.setIcon(app, iconPath)` called
3. Helper tool version checked; installed/updated if needed (`installHelper.sh`)
4. `helper.sh` executes: `sudo fileicon set <app> <image>`
5. App list refreshed

## State Management
- `@StateObject` / `@ObservedObject` for reactive UI
- `@Published` on `IconManager` for app list + search results
- `@AppStorage` (UserDefaults) for persistent settings

## Key Entry Points
- `IconChangerApp.swift:1` — `@main`, Sparkle init, window sizing (500–750 × 300–500)
- `ContentView.swift:1` — permission gate, routes to `IconList`
