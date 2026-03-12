<!-- Generated: 2026-03-12 | Files scanned: 18 | Token estimate: ~300 -->

# Dependencies & Integrations

## Swift Package Dependencies

| Package | Source | Purpose |
|---------|--------|---------|
| `Sparkle` | github.com/sparkle-project/Sparkle | Auto-update framework; SUFeedURL in Info.plist |
| `SwiftyJSON` | github.com/SwiftyJSON/SwiftyJSON | Algolia JSON response parsing in `Request.swift` |
| `LaunchPadManagerDBHelper` | github.com/underthestars-zhy/LaunchPadManagerDBHelper | Read macOS LaunchPad SQLite DB for installed apps |

## External Services

| Service | Endpoint | Auth |
|---------|----------|------|
| macOSicons.com (Algolia) | `https://[queryHost]/1/indexes/macOSicons/query` | x-algolia-application-id + x-algolia-api-key (hardcoded in Config.swift) |

## Bundled Binaries / Scripts

| File | Purpose |
|------|---------|
| `fileicon` (binary, ~25KB) | CLI tool: sets/removes macOS application icons |
| `helper.sh` | Wraps fileicon with sudo |
| `installHelper.sh` | Writes sudoers.d entry for passwordless icon changes |

## System Integrations
- **macOS TCC.db** — Full Disk Access permission check
- **macOS LaunchPad database** — app enumeration
- **sudoers** — privileged file icon writes (via `installHelper.sh`)
- **Sparkle update feed** — `sparkle.xml` served from project CDN

## Localization
- English (`en.lproj/Localizable.strings`) — 31+ keys
- French (`fr.lproj/Localizable.strings`) — 31+ keys
