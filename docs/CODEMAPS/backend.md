<!-- Generated: 2026-03-12 | Files scanned: 18 | Token estimate: ~400 -->

# Backend / Business Logic

## Core Manager
`IconManager.swift` (216 lines) — singleton `IconManager.shared`

| Method | Purpose |
|--------|---------|
| `loadApps()` | Reads LaunchPad DB via `LaunchPadManagerDBHelper.getAllAppInfos()` |
| `setIcon(app, iconPath)` | Installs helper if needed, runs `helper.sh` via `Process` |
| `resetIcon(app)` | Removes custom icon via `fileicon` |
| `checkHelperVersion()` | Compares bundled vs installed helper version in UserDefaults |
| `installHelper()` | Runs `installHelper.sh` (writes sudoers entry) |

## API Controllers (`Request.swift`, 167 lines)

### Icon Search
```
MyQueryRequestController.sendRequest(query: String)
  → POST https://[queryHost]/1/indexes/macOSicons/query
  → Headers: x-algolia-application-id, x-algolia-api-key
  → Body: { hitsPerPage: 100, query, filters, page }
  → Returns: [IconRes]
```

### Image Download
```
MyRequestController.sendRequest(URL)
  → GET <icnsUrl>
  → Returns: Data (image bytes)
```

## Helper Tool Chain
```
Bundle/fileicon          ← binary (25KB), sets macOS file icons
Bundle/helper.sh         ← "sudo '%fileicon' set '%app' '%image'"
Bundle/installHelper.sh  ← writes /etc/sudoers.d/IconChanger entry
```

## Permission Check
`FullDiskPermision.swift` — `FullDiskPermision.shared`
- Reads `/Library/Application Support/com.apple.TCC/TCC.db` to detect Full Disk Access
- Publishes `hasPermission: Bool`

## Utilities
| File | Purpose |
|------|---------|
| `AliasName.swift` (74 lines) | UserDefaults-backed alias map; fuzzy app name matching |
| `String+RangeSubscript.swift` (22 lines) | String subscript via `Range<Int>` |
| `URL+Universal.swift` (22 lines) | Cross-platform path helpers |
| `URL+Document.swift` (20 lines) | Returns user Documents directory URL |
| `Config.swift` (12 lines) | App constants (API keys, default host) |
