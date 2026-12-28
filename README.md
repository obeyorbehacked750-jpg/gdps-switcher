<p align="center">
  <img src="logo.png" width="128" alt="GDPS Switcher Logo" />
</p>

<h1 align="center">GDPS Switcher</h1>

<p align="center">
  Simple mod that lets you switch between Geometry Dash Private Servers (GDPS).
</p>

<p align="center">
  <img src="resources/switchServer.png" width="40" alt="Switch Server" />
  <img src="resources/edit.png" width="40" alt="Edit Server" />
  <img src="resources/import.png" width="40" alt="Import Servers" />
  <img src="resources/export.png" width="40" alt="Export Servers" />
  <img src="resources/gdlogo.png" width="40" alt="Built-in Servers" />
</p>

## Installation (GD 2.2091)
1. Install **Geode v6.1.0+** for Geometry Dash `2.2091`.
2. Install **both** `.geode` files from this update:
   - `km7dev.server_api.geode` (`v4.1.0` — required dependency)
   - `km7dev.gdps-switcher.geode` (`v2.1.0`)
3. Restart Geometry Dash.

## Features
| Icon | Action |
| :---: | :--- |
| <img src="resources/switchServer.png" width="28" alt="Switch Server" /> | Open the server switcher menu and switch between GDPS servers |
| <img src="resources/edit.png" width="28" alt="Edit Server" /> | Add, edit, or customize server names, URLs, and save folders |
| <img src="resources/import.png" width="28" alt="Import" /> | Import a saved server list (`.json`) |
| <img src="resources/export.png" width="28" alt="Export" /> | Export your server list (`.json`) |
| <img src="resources/gdlogo.png" width="28" alt="Built-in Servers" /> | Switch back to the built-in Geometry Dash servers |

- Separate saves, songs, and SFX per server
- MOTD and custom server logo support (server owners see [Server Integration](https://github.com/Kingminer7/gdps-switcher/wiki/Server-Integration))

## What's Updated in This Port
- Updated `km7dev.server_api` to **Geode v6** and **GD `2.2091`** (replaced legacy `2.2081` hardcoded memory offsets with canonical Boomlings URLs and migrated to `GEODE_EVENT_EXPORT` + `<Geode/loader/EventExport.hpp>`).
- Updated `km7dev.gdps-switcher` to **Geode v6** and **GD `2.2091`** (updated filesystem path handling, `TextInput::setTextColor`, and stripped `include/` API header paths).
- Fixed GitHub Actions workflows to use `geode-sdk/build-geode-mod@main` and `windows-latest`.

## Notes & Known Problems
- GDPS Switcher does **not** create servers—it only lets you connect to existing ones.
- Servers that don't support the current GD version will not work.
- Some mods may not function properly on private servers.

## Credits
- Original mod by **km7dev** and **Alphii** ([`AlphiiGD/gdps-switcher`](https://github.com/AlphiiGD/gdps-switcher))
- [Brift](https://x.com/BriftXD) — Pencil icon
- [Geode Discord](https://discord.com/geode) — Help and troubleshooting
- [Uproxide](https://x.com/uproxide) — Event levels in 2.206
- [TheSillyDoggo](https://github.com/TheSillyDoggo) — Mac bindings for event levels in 2.206
- [OmgRod](https://github.com/OmgRod) — Suggesting and initial implementation of the API
- [RighteousRyan](https://github.com/RighteousRyan1) — Save file bug testing
- [cdc](https://github.com/cdc-sys) — Regex for server URLs
