<!-- Generated: 2026-03-12 | Files scanned: 18 | Token estimate: ~450 -->

# Frontend (SwiftUI Views)

## View Tree
```
IconChangerApp (App)
└── WindowGroup
    └── ContentView (95 lines)
        ├── FullDiskPermision view (37 lines) — shown if no permission
        └── IconList (165 lines) — main UI
            ├── SearchBar (inline)
            ├── LazyVStack: AppRow per app
            │    └── context menu: Change Icon, Reset, Set Alias, Remove
            └── .sheet → ChangeView (113 lines)
                 ├── TabView
                 │    ├── macOSicons tab → ImageView grid (72 lines)
                 │    └── Local tab → LocalImageView (60 lines)
                 └── drag-drop overlay
```

## Key Components

| File | Lines | Role |
|------|-------|------|
| `ContentView.swift` | 95 | Permission check + root routing |
| `IconList.swift` | 165 | App list, search, drag-drop, context menus |
| `ChangeView.swift` | 113 | Icon picker sheet (remote + local tabs) |
| `ImageView.swift` | 72 | Async remote icon preview grid |
| `LocalImageView.swift` | 60 | Local file icon preview |
| `FullDiskPermision.swift` | 37 | Permission instructions UI |
| `SettingView.swift` | 41 | Settings: API host config |
| `SetAliasNameView.swift` | 42 | Alias name input dialog |
| `AutoUpdater.swift` | 39 | Sparkle CheckForUpdates button |

## State Bindings
- `IconManager.shared.apps: [AppInfo]` → drives `IconList` app rows
- `IconManager.shared.searchResults: [IconRes]` → drives `ImageView` grid
- `@AppStorage("queryHost")` → `SettingView` text field
- `@AppStorage("AliasName")` → decoded by `AliasName` helper

## Settings Scene
- `SettingView` shown via `Settings {}` scene in `IconChangerApp`
- Single field: custom Algolia API host
