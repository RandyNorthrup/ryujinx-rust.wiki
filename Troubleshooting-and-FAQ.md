# SwitchEmu Troubleshooting & FAQ

Answers to common questions about SwitchEmu, and fixes for keys, firmware, black screens, and caches. If one game misbehaves, check its known issues in the **[compatibility database](https://compat.switchemu.dev)** first. Downloads and an overview are at **[switchemu.dev](https://switchemu.dev)**.

---

## SwitchEmu Frequently Asked Questions

### Where do I get `prod.keys`, firmware, or Switch / Switch 2 ROMs?
SwitchEmu is an open-source emulator and does **not** distribute copyrighted keys, firmware, or games. Dump them legally from your own Nintendo Switch / Switch 2 hardware using standard homebrew dumping tools.

### Is SwitchEmu a port of Ryujinx?
Partly. The Switch 1 core is a Rust port of Ryujinx, the MIT-licensed emulator written in C#, which was also the reference for testing and debugging. Switch 2 support, native 4K mode, Big Picture mode, and the cheat engine are clean-room work added on top: they were not ported from Ryujinx. The Switch 2 GPU code follows public NVIDIA documentation and the MIT-licensed Mesa drivers.

### Which firmware, key versions, and formats are supported?
SwitchEmu `v0.5.0` supports:
- **Nintendo Switch 1 (`NX`)**: `.nsp`, `.xci` (including automatic bundled `Patch` CNMT loading on revised carts), `.nsz`/`.ncz`, `.nro`, BKTR updates, and DLC up through **Firmware 23.6.0 / Keys 23.5.0+**.
- **Nintendo Switch 2 (`Ounce`)**: `.nup` and `zbic` compressed packages (with disk-backed `/var/tmp` extent caching on Linux to prevent `/tmp` `tmpfs` exhaustion), native 4K (`3840×2160`) & `120 Hz` display modes, and Switch 2 firmware/keyset derivation (symmetric Switch 1/2 fallback).

### How can I check if a ROM dump is valid or corrupted?
Run SwitchEmu's built-in container/NCA integrity verifier before launching:
```bash
./target/release/ryujinx-rust --verify-rom /path/to/game.nsp
```

### Does SwitchEmu support Switch 2 Big Picture Mode and Joy-Con 2 Optical Mouse?
Yes! Launch `./target/release/ryujinx-rust --big-picture` (or press **`F11`** in the launcher) for the controller-first Switch 2 HOME interface, and press **`F12`** in-game to toggle **Joy-Con 2 Optical Mouse Mode**.

### Where can I check game compatibility, refresh-rate tiers, or submit a test report?
Visit our live Compatibility Portal at **[https://compat.switchemu.dev](https://compat.switchemu.dev)** for per-refresh-rate (`30 / 60 / 120 / 144 Hz`) quality-tier benchmarks per GPU, pass `--auto-tune --auto-target-fps <HZ>` to auto-adjust settings for your PC, or click **RPT** in Switch 2 Big Picture Mode to submit a privacy-sanitized report directly from the emulator.

### Does SwitchEmu support updates (BKTR), DLC, mods, and cheats?
Yes! In the desktop GUI, select any title → **Properties** to attach `.nsp` updates (BKTR), add DLC `.nsp` packages, install Atmosphère ExeFS IPS / LayeredFS `.zip` mods, and load Atmosphère `.txt` / `.pchtxt` cheats. Press **`F2`** during gameplay to hot-reload cheats live.

### Can I migrate saves from Ryujinx, Yuzu, Eden, Citron, or Sudachi?
Yes! Open **Profiles → External Emulator Sync** to detect existing installs and import keys, firmware, and per-title saves with one click, or back up/restore any title's save folder as a ZIP archive under **Content → Properties**.

---

## Fixes for Common SwitchEmu Problems

### "Keys: Missing" or "FW: Missing" in the status bar
- Open **Settings → System** and install both `prod.keys` and your firmware ZIP/folder.
- Alternatively, pass `--keys <dir> --firmware <dir>` via CLI.
- Ensure `prod.keys` is not empty and matches your firmware's master key generation.

### Black screen or slow first boot on a new game
- First launch compiles the title's guest AArch64 blocks into the native PPTC cache (`pptc_<fp>.bin`) and Maxwell/Ampere shaders into `vulkan_pso.bin`. Subsequent warm launches reload both caches in milliseconds.
- Verify your GPU driver is up to date (Vulkan 1.2+ required for the Vulkan backend; Intel Arc/Iris Xe, NVIDIA GeForce, and AMD Radeon drivers all support `VK_EXT_graphics_pipeline_library`).

### Corrupted PPTC or shader cache after a major update
- Open **Library → Properties** for the affected title and click **Purge PPTC Cache** or **Purge Shader Cache**, or purge globally under **Settings → CPU / Graphics**.

### Submitting Bug Reports & Crash / App Dumps
SwitchEmu makes sending crash and diagnostic dumps effortless and privacy-safe (automatically stripping usernames, local paths, `prod.keys`/`title.keys`, firmware, ROMs, and saves):
- **In-App (Fastest)**: Open **SwitchEmu → Support** (or `BUG` in Big Picture Mode), click **Upload Dump & Get Ref ID**, and then click **File Issue on GitHub (Pre-filled)** — or click **Export Dump Bundle (`.zip`)** to attach manually.
- **From CLI**:
  ```bash
  ./target/release/ryujinx-rust --export-dump
  ./target/release/ryujinx-rust --upload-dump
  ```
- **Live Community Triage**: Join our **[SwitchEmu Discord Community](https://discord.gg/UJwzDaa5aY)** and share your `DUMP-...` reference ID or `.zip` bundle in `#bug-reports` or `#crash-dumps`, or open an issue on [GitHub Issues](https://github.com/RandyNorthrup/ryujinx-rust/issues/new/choose).
