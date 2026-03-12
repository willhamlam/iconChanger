<!-- Generated: 2026-03-12 | Files scanned: 18 | Token estimate: ~300 -->

# Data Models & Persistence

## Data Models

### `IconRes` (`IconRes.swift`, 15 lines)
Remote icon search result from Algolia/macOSicons.
```swift
struct IconRes {
    let appName: String
    let icnsUrl: String
    let lowResPngUrl: String
    let downloads: Int
}
```

### `LaunchPadManagerDBHelper.AppInfo` (external package)
Installed macOS application metadata.
```
AppInfo {
    name: String        // display name
    bundleId: String    // e.g. com.apple.Safari
    path: String        // /Applications/Safari.app
    icon: NSImage?
}
```

## Persistence

| Storage | Key | Type | Purpose |
|---------|-----|------|---------|
| UserDefaults | `helperToolVersion` | String | Installed helper version; triggers reinstall on mismatch |
| UserDefaults | `queryHost` | String | Algolia API host override |
| UserDefaults | `AliasName` | JSON String | `[bundleId: aliasName]` dictionary |
| UserDefaults | `FullDisk` | Bool | Cached permission state |

## External Data Sources
- **macOS LaunchPad SQLite DB** — read-only via `LaunchPadManagerDBHelper`
  - Refreshed on window focus (`onReceive(NSWindow.didBecomeKeyNotification)`)
- **macOSicons.com Algolia index** — `macOSicons` index, queried per search
