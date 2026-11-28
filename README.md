# TelePulse

TelePulse is a Kotlin and Jetpack Compose Android messaging client rewritten from the imported Nagram / NekoX project architecture, preserving core power-user messaging workflows with distinct TelePulse branding and GPLv3 licensing.

## Implemented Features

- **Multi-Account & DC Management**: Unlimited local account profiles with Data Center badges (`DC1`–`DC5`), Official / Test DC server switching, custom App ID/Hash configuration, and QR login preview.
- **Folder Tabs & Dialog Controls**: Filterable folder tabs (`All`, `Unread`, `Groups`, `Channels`, `Bots`, `Saved`), unread counters, dialog sorting modes (`Default`, `Unread & Remind Priority`, `Unread Count`), mark-all-read, create group without inviting members, and long-press scrollable chat previews.
- **Power Chat & Composer**:
  - Editable inline text styles (`Bold`, `Italic`, `Monospace`, `Spoiler`, `Strikethrough`, `Quote`) with **Undo / Redo** history.
  - **NekoX Input Menu** for toggling link preview disablement and silent sends.
  - **Message Actions**: Quick Reply, **Invert Reply**, **Combine Messages**, **Forced Copy** (including copy-restricted channels), **Save to Saved Messages**, **Unpin All / Selected**, **Translate & OpenCC**, **Message Stats**, optional **5-second Regret Recall**, auto-delete timer, group-to-supergroup upgrade, and delete-all history.
- **Proxy Manager**: Support for `VMess`, `Shadowsocks`, `SSR`, `Trojan`, `SOCKS5`, and IPv6 `MTProto` URIs, subscription feeds, live TCP latency checks, ping sorting, unusable node cleanup, auto-switch/VPN safeguards, and Canvas QR sharing.
- **Power Tools**: Regex/plain **Text Replacer** with live sandbox, **OpenCC** Simplified/Traditional Chinese converter & translator workbench, **Sticker Pack** manager with JSON backup/restore & **EPK3 v3** inspector, **OpenKeychain PGP** sign/verify utility, active session manager, and blocked user manager with **Unblock All**.
- **Themes & Localization**: Material 3 theme presets, Material You dynamic colors, dark/light modes, Persian Solar Hijri calendar dates, and local Room + DataStore persistence.

## Stubbed / Simulated Areas

- **Live MTProto / Network Transport**: Replaced native C++ JNI (`libtmessages.so`, `tgcalls`, `ffmpeg`) with local Room persistence and deterministic local handlers (`TODO`: integrate pure-Kotlin MTProto or TDLib transport for live Telegram servers).
- **External Cloud Translation & Push**: Translation workbench and proxy subscription refresh run locally (`TODO`: wire optional Google Cloud / Yandex Translate keys and push delivery).

## License

Licensed under the GNU General Public License v3.0 — see [LICENSE](LICENSE).
