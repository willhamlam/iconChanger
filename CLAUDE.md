# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Run

This is an Xcode project — there is no CLI build/test/lint setup.

- **Open**: `open IconChanger.xcodeproj` (requires Xcode ≥ 13.3)
- **Build**: `⌘B` in Xcode, or `xcodebuild -project IconChanger.xcodeproj -scheme IconChanger`
- **Run**: `⌘R` in Xcode (macOS 12.3+ required)
- **Tests**: No test targets exist in this project

## Architecture

### Permission Gate
The app's first action on launch is checking Full Disk Access via `FullDiskPermision.shared`. `ContentView` branches on `hasPermision`: if false, it shows instructions; if true, it shows `IconList`. The window resizes dynamically based on permission state (500×300 → 750×500).

### Core Flow: Setting an Icon
1. `IconList` shows apps sourced from `IconManager.shared.apps` (populated via `LaunchPadManagerDBHelper` reading the macOS LaunchPad SQLite DB).
2. User opens `ChangeView` for an app — this triggers `IconManager.getIcons()`, which fires up to 4 parallel Algolia queries (appName, URL name, CFBundleName, alias).
3. Selecting an icon calls `IconManager.setImage()`, which: saves a PNG to `~/Documents/icon.png`, patches `helper.sh` with the target paths, runs it via `safeShell()`, then restores `helper.sh` to its template state.
4. The helper requires sudo — `installHelperTool()` copies `fileicon` + `helper.sh` to `~/Documents/` and runs `installHelper.sh` via `NSAppleScript` to write a sudoers entry. This only runs when `Config.helperToolVersion` doesn't match the stored UserDefaults version.

### Alias System
`AliasName` merges a hardcoded `names` dictionary with user-defined aliases stored as JSON in UserDefaults key `"AliasName"`. The alias is keyed by the app's `.app` filename (without extension), not the display name. When an app produces no search results, the user can set an alias via `SetAliasNameView`.

### Algolia Query
`MyQueryRequestController` POSTs to `https://[queryHost]/1/indexes/macOSicons/query`. The `queryHost` defaults to `p1txh7zfb3-2.algolianet.com` and is user-configurable in Settings. The API key and app ID are hardcoded in `Request.swift` (they are public read-only keys belonging to macOSicons.com). Results are filtered client-side to match the query string, then sorted by download count.

### Helper Tool Versioning
`Config.helperToolVersion` (currently `23`) is an integer bumped whenever `installHelper.sh` or `helper.sh` changes. On each icon-set operation, the stored UserDefaults value is compared; a mismatch triggers reinstallation.

## Key Constraints

- **System apps cannot have their icons changed** — SIP prevents writes to system app bundles.
- **Full Disk Access is mandatory** — without it, the LaunchPad DB is unreadable and the app shows nothing.
- **`setContent()` patch-and-restore pattern** — `helper.sh` and `installHelper.sh` are template files that get path placeholders (`%fileicon`, `%app`, `%image`, `%path`) replaced at runtime, executed, then restored. Never add logic that persists state into these shell files.
- **`IconRes` must conform to `Hashable`** — results from multiple queries are deduped via `Set(res)`.
