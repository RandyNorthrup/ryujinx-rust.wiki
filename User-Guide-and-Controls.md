# SwitchEmu User Guide: Big Picture Mode, Settings, Hotkeys, and Controllers

SwitchEmu includes both a controller-first **Switch 2 Big Picture Mode (`--big-picture`)** and a classic `iced` 0.14 **Desktop Shell**, plus a `winit` hardware-accelerated presentation window for live Switch 1 & Switch 2 gameplay. Not installed yet? Start at **[switchemu.dev](https://switchemu.dev)** or **[Getting Started](Getting-Started)**, and look up your game in the **[compatibility database](https://compat.switchemu.dev)**.

---

## Switch 2 Big Picture Mode (`--big-picture` / `F11`)

Launch directly into 10-foot couch/handheld mode with `./ryujinx-rust --big-picture` or switch seamlessly between Desktop Mode and Big Picture Mode at any time:
- **Authentic Switch 2 Dark & Light HOME Shell**: Rounded cover-art tile carousel with glowing electric cyan / coral-red active focus ring, floating title headline, `"DOCKED 4K"` indicator, Switch 1 / Switch 2 / Format / Version badges, **Auto-Tune** & `120 / 144 / 240 Hz` Quick Settings presets, **"Star on GitHub"** dock action, and circular bottom dock (`ALL`, `S2`, `S1`, `FAV`, `DB`, `RPT`, `BUG`, `DSC`, `SET`, `PAD`, `UPD`, `WIN`).
- **100% Controller & Keyboard Navigable**: Edge-detected D-Pad and analog-stick repeat (`A` Launch, `B` Back/Desktop, `+` Game Options, `Y` Quick Settings, `L`/`R` Filter Tabs) via `gilrs` gamepads or keyboard — zero mouse required.
- **Built-In Compatibility, Bug & Crash Dump Reporting (`RPT` / `BUG` / `DSC` Dock Icons)**: Submit privacy-sanitized compatibility reports, upload crash/diagnostic dumps with a shareable `DUMP-...` reference ID, file pre-filled GitHub issues, or jump into our **[Discord Community](https://discord.gg/UJwzDaa5aY)** straight from the emulator.

<p align="center">
  <img src="images/big-picture-ui.jpg" alt="SwitchEmu Big Picture Mode with a row of Switch games" width="760" />
</p>

---

## SwitchEmu Desktop App Overview

### 1. Switch Game Library (Grid & List Views)
- Decodes real Switch 1 Control-NCA, Switch 2 `.nup`, and homebrew NRO cover art automatically; titles without embedded artwork display the retro **SE** emblem.
- Search instantly by **title name, publisher, or 16-digit Title ID**, filter by console family (`Switch 1`, `Switch 2`) or format (`NSP`, `XCI`, `NSZ`, `NUP`, `NRO`), toggle **Favorites**, and switch between **Grid** and **List** views.
- Status badges indicate attached `+UPDATE` (BKTR), `+DLC`, `+MOD`, and per-game custom profiles at a glance.

<p align="center">
  <img src="images/gui-library.png" alt="SwitchEmu Library View" width="760" />
</p>

### 2. Emulator Settings (7 Tabs)
Configure every subsystem live and persist to `Config.json`:
- **General**: Game directories, dark/light theme, UI locale (all **20 Switch/Ryujinx locales**, 996 keys, including RTL support), Discord Rich Presence.
- **System**: Docked (1080p / 1440p S2) vs Handheld (720p), DRAM expansion (`4 GiB` / `6 GiB` / `8 GiB` / `12 GiB`), system region/language/timezone, RTC clock offset, one-click Keys & Firmware installers.
- **CPU**: PPTC native code cache toggle, memory mode, background Tier-1 optimization.
- **Graphics**: Vulkan / OpenGL backend selector, **Auto-Adjust Performance Settings (`--auto-tune`)** + one-click **Auto-Tune Now** (`30/60/120/144 Hz` targets), Native 4K (`3840×2160`) Docked toggle, VSync mode (`Switch` up to `120 Hz` on Switch 2, `Unbounded`, `Custom Hz` with `120/144/240 Hz` presets), resolution scale (`0.5×` to `4×` + custom), aspect ratio, scaling filter (`Bilinear`, `Nearest`, `AMD FSR`), anti-aliasing (`None`, `FXAA`, `SMAA`), anisotropic filtering (`Auto`, `2×`–`16×`), VRAM usage mode (`Aggressive`, `Balanced`, `Conservative`), shader cache, MacroHLE, ASTC recompression, and live performance HUD.
- **Audio**: Output device selector (`cpal` native audio + time-stretching), master volume slider.
- **Network**: LAN LDN multiplayer configuration and host interface selection.
- **Logging**: Granular `tracing` filter controls.

<p align="center">
  <img src="images/gui-settings.png" alt="SwitchEmu Settings View" width="760" />
</p>

### 3. Content, Mods, Cheats & Per-Game Profiles
Select any title and click **Properties** to manage:
- **Updates (BKTR `.nsp`) & Bundled Retail Patches**: Layer external update `.nsp`/`.nsz` packages per title; revised retail gamecards (`Rev 1`–`Rev 9` `.xci`) and Super-XCIs/NSPs with bundled `Patch` CNMTs are detected and layered automatically.
- **DLC (`.nsp`)** packages per title.
- **Mods**: Install `.zip` Atmosphère/Ryujinx ExeFS IPS or LayeredFS mods and toggle them individually.
- **Cheats (Switch 1 & Switch 2 `dmnt:cht`)**: Load Atmosphère `cheats/<build_id>.txt` and `.pchtxt` patches (with live `F2` hot-reload and automatic byte restoration), or import the official curated **[SwitchEmu Cheat Archive](https://compat.switchemu.dev/downloads/switchemu-cheats-archive.zip)** covering all 17 Switch 2 + 17 Switch 1 flagships (`--import-cheats switchemu-cheats-archive.zip`).
- **Save Manager & Inspector**: One-click ZIP backup, restore, delete, `--import-save` (auto-unwraps JKSV/EdiZon wrapper dirs & supports `--device-save`), `--inspect-save` container analyzer, and direct save migration from existing Ryujinx, Yuzu, Eden, Citron, or Sudachi installations.
- **Per-Game Overrides**: Override backend, resolution scale, VSync, DRAM size, VRAM mode, shader cache, PPTC, and HUD per Title ID.

### 4. Profiles, Virtual Amiibo & Help / About
Manage Switch user profiles, load `.bin` or virtual `.json` Amiibo tags, sync keys/firmware/saves from external emulators, verify ROM integrity (`--verify-rom`), open **Star on GitHub** from Help/About, and inspect version & build diagnostics.

<p align="center">
  <img src="images/gui-about.png" alt="SwitchEmu Profiles and About Panel" width="760" />
</p>

### 5. Support Tab — Bug Reports, Crash / App Dumps & Discord Community
Open the **Support** tab in the top navigation bar (or click **Report Bug / Dump** on any game's Properties page, or click the auto-detected **Crash Recovery Banner** after a panic):
- **Automatic Crash Dump Capture**: Any panic automatically writes a privacy-sanitized crash dump (`<data-dir>/crash_dumps/crash_*.json`) containing the backtrace, active Title ID/backend, and recent log tail — zero keys, ROMs, usernames, or local paths.
- **Upload Dump & Get Ref ID**: Uploads a sanitized diagnostic bundle directly to `https://compat.switchemu.dev/api/dumps` (30-day auto-expiry) and returns a shareable `DUMP-...` viewer URL.
- **File Issue on GitHub (Pre-filled)**: Opens the matching GitHub Issue Form (`bug_report.yml`, `crash_dump.yml`, or `feature_request.yml`) with your Dump Reference ID, SwitchEmu version, OS/CPU/GPU, graphics backend, and summary pre-filled.
- **Export Dump Bundle (`.zip`)**: Saves a local `switchemu_dump_*.zip` (containing `diagnostic_bundle.json`, `summary.txt`, `sanitized_config.json`, `recent_log.txt`, and `crash_backtrace.txt`) ready to drop into GitHub Issues or Discord `#crash-dumps`.
- **Discord Community**: Click **Discord** in the top bar (or visit **[discord.gg/UJwzDaa5aY](https://discord.gg/UJwzDaa5aY)**) for live help and triage.

---

## SwitchEmu Keyboard Hotkeys (`F1` to `F12`)

| Hotkey | Action |
|---|---|
| **`F1`** | Cycle VSync mode (`Switch` → `Unbounded` → `Custom Hz`) |
| **`F2`** | Hot-reload Atmosphère cheats from disk |
| **`F3`** | Toggle live Vulkan performance HUD overlay (FPS, frametime, shaders, docked, VSync) |
| **`F4`** | Toggle Turbo Mode (speed multiplier scales both VSync and guest `CNTPCT_EL0` coherently) |
| **`F5`** | Pause / Resume emulation |
| **`F7`** | Toggle Mouse-to-Right-Stick camera panning (cursor lock) |
| **`F8`** | Save lossless PNG screenshot to `<data-dir>/screenshots/` |
| **`F9`** | Hot-toggle Docked (1080p) ↔ Handheld (720p) mode |
| **`F10`** | Mute / Unmute audio |
| **`F11`** | Toggle Borderless Fullscreen (or Desktop ↔ Big Picture Mode in the launcher) |
| **`F12`** | Toggle **Joy-Con 2 Optical Mouse Mode** (maps desktop mouse directly to Switch 2 HID mouse input) |
| **`Ctrl + R`** | Soft-reset current title |

---

## Controller, Joy-Con 2 Mouse, and Keyboard Mapping

- **Gamepads (Players 1–8)**: Automatic live detection via `gilrs` (Xbox, DualSense/DualShock, Switch Pro Controller, 8BitDo, Steam Deck, Generic XInput/HID), plus DSU/SDL3 motion support.
- **Joy-Con 2 Optical Mouse (`F12`)**: Native Switch 2 optical mouse pointer & click emulation for Switch 2 titles supporting Joy-Con 2 mouse input.
- **Touchscreen**: Left-click and drag directly inside the gameplay window to interact with Switch touchscreen UIs (scaled to `1280×720` handheld coordinates).
- **Default Keyboard (Player 1 Pro Controller)**: Configurable in **Input** tab with interactive key capture.
