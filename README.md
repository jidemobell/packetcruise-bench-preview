<p align="center">
  <img src="assets/packetcruise-icon.svg" alt="PacketCruise Bench icon" width="96" />
</p>

<h1 align="center">PacketCruise Bench</h1>

<p align="center"><em>A native macOS app for running GNS3 network labs — no Qt, no browser tab, no Electron.</em></p>

> **Unofficial.** PacketCruise Bench is not affiliated with, endorsed by, or sponsored by GNS3 Technologies. GNS3 is a trademark of its respective owner. "Works with GNS3" describes compatibility only.

PacketCruise Bench starts the GNS3 server from your installed GNS3 app on a loopback-only port, opens the bundled **GNS3 Web UI** in a native Tauri window, and applies a modern dark theme. It is part of the PacketCruise family of network tools.

![PacketCruise Bench — projects list](assets/screenshots/projects.png)

![PacketCruise Bench — project workspace](assets/screenshots/workspace.png)

## What it does

- Finds `gns3server`, `ubridge`, `dynamips` and `vpcs` in `/Applications/GNS3.app/Contents/MacOS/` (or `PATH`), and inherits your image and project paths from the GNS3 config
- Writes a loopback-only server config on a free port (`auth = False`; credentials are never copied)
- Starts the server in its own process group and waits for `/v2/version`
- Opens the bundled GNS3 Web UI in a native window with a glass-dark theme
- Adds an **Image Library** drawer: scans local GNS3 image folders, shows registered vs unregistered images, lets you assign a symbol, and registers unregistered IOS `.image` files as local Dynamips templates (with per-platform RAM/NVRAM/slot defaults)
- Stops the server (and any `ubridge`/`dynamips`/`vpcs` children) on quit or `SIGTERM`

You never need to run `gns3server` yourself, and you never need to start the GNS3 desktop app.

## What it is not

- **Not a fork of GNS3** and not an official GNS3 client — it launches the unmodified GNS3 server
- **Does not bundle GNS3 binaries** in this release — install the official GNS3 app first
- **Does not include IOS images** or any other vendor software — Dynamips nodes need your own images, exactly as in GNS3
- **Never downloads or uploads images** — the Image Library only reads local files you already have; Cisco IOS/ASAv images remain under Cisco's own licence

## Features

### A native shell for the GNS3 Web UI

- Loopback-only GNS3 server started automatically on a free port
- Injected dark theme restyles the app chrome, projects/servers tables, search field, project canvas, floating toolbars, summary panel, dialogs, menus, form controls and the embedded xterm web console
- Embedded Web console (dark, monospace xterm) with the Electron-only right-click **Console** routed to **Web console**
- Process-group shutdown on window close, Cmd+Q or `SIGTERM`/`SIGINT`/`SIGHUP`; error dialog with log and config paths if the server fails

### Image Library

Open the **Image Library** pill in the bottom-right corner:

- **Scans** the GNS3 `images_path` you already configured (`IOS/`, `QEMU/`, `IOU/`) and optionally an **extra folder** (for example `~/Downloads/downloadedimages`), read-only
- **IOS `.image` files** are matched to a Dynamips platform from their filename (e.g. `c3745-…` → `c3745`) and shown with GNS3's defaults (RAM, NVRAM, iomem, slots, WICs) and a symbol picker
- Press **Register template** to create the local Dynamips template via the GNS3 API — it appears in the router palette immediately
- Already-registered images show their template and let you change the symbol in place
- **Archives (`.zip`), partial downloads and unknown files** are flagged with guidance; QEMU `.qcow2` / IOU `.bin` images are listed for awareness
- Nothing is uploaded or bundled; the scanner ignores GNS3's `.md5sum` sidecars and built-in helper disks

## Requirements

- macOS on Apple Silicon (the workspace scripts target `aarch64-apple-darwin`)
- The official **GNS3** app installed (so `/Applications/GNS3.app` exists), **or** `gns3server` on `PATH` plus a working `ubridge`

## Status / roadmap

- **v0.1** — walking skeleton, arm64 build, theme injection, graceful shutdown, error dialog
- **v0.2** — console fixes (embedded Web console, dark/monospace xterm), **Image Library** scanner and IOS template registration
- **Next (M1)** — settings/log viewer, restart server, single instance, native menu
- **Later (M2)** — decide whether to keep the upstream Web UI or maintain a UI fork; optional self-contained build that bundles GNS3 components; QEMU/ASAv template creation via GNS3 VM

## Tech at a glance

Tauri 2 desktop shell in Rust, with the bundled GNS3 Web UI served unmodified over loopback HTTP/WebSocket. A CSS/JS theme is injected at runtime; credentials and vendor images are never bundled.

## Licence and upstream

PacketCruise Bench is **GPL-3.0-or-later**. Upstream components it runs are **GPL-3.0**:

- [GNS3/gns3-server](https://github.com/GNS3/gns3-server) — pinned against **2.2.63**
- [GNS3/gns3-web-ui](https://github.com/GNS3/gns3-web-ui) — **2.2.58**, bundled inside the gns3-server package and served at `/static/web-ui/`
- [GNS3/gns3-gui](https://github.com/GNS3/gns3-gui) — not used

See [LICENSE](LICENSE).

## Source code

The source code for PacketCruise Bench is **private**. This repository is a public preview containing documentation and screenshots only.

For a walkthrough or demo, open an issue here or reach [@jidemobell on GitHub](https://github.com/jidemobell).

---

© 2026 Olajide Olaniyan. PacketCruise Bench is licensed under GPL-3.0-or-later. See [LICENSE](LICENSE).
