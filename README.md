# VPN

open VPN control (vortix's interactive dashboard)

Part of the [zunder](https://github.com/atirelli3/zunder) launcher plugin set used by [archx](https://github.com/atirelli3/archx) — see it listed in [zunder-plugins](https://github.com/atirelli3/zunder-plugins). Vendored into archx by commit + sha256 pin in `tools/vendor/zunder-plugins.txt`.

## Commands

- `vpn open` — open VPN control (vortix's interactive dashboard)
- `vpn import [filter|path]` — import a VPN configuration
- `vpn connect <query>` — connect to a VPN profile
- `vpn disconnect` — disconnect the active VPN
- `vpn list` — list all the VPN profiles

## Demo

![VPN demo](demo.gif)

## Requirements

Needs the [zunder](https://github.com/atirelli3/zunder) launcher itself. See the plugin's own source for any further runtime dependency.
