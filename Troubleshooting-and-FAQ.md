# Troubleshooting & FAQ

---

## Frequently Asked Questions

### Where do I get `prod.keys`, firmware, or Switch ROMs?
SwitchEmu is an open-source, clean-room emulator and does **not** distribute copyrighted keys, firmware, or games. Dump them legally from your own Nintendo Switch hardware using standard homebrew dumping tools (e.g., Lockpick_RCM, TegraExplorer, nxdumptool).

### Which firmware and key versions are supported?
SwitchEmu supports Switch system firmware and matching keysets up through **Firmware 23.6.0 / Keys 23.5.0+** (including shared fonts, timezones, Mii data, and HOS services). Always use a `prod.keys` file that matches or exceeds the key generation of your installed firmware and game updates.

### Does SwitchEmu support updates (BKTR), DLC, mods, and cheats?
Yes! In the desktop GUI, select any title → **Properties** to attach `.nsp` updates (BKTR), add DLC `.nsp` packages, install Atmosphere ExeFS IPS / LayeredFS `.zip` mods, and load Atmosphère `.txt` / `.pchtxt` cheats. Press **`F2`** during gameplay to hot-reload cheats live.

### Can I migrate saves from Ryujinx, Yuzu, Eden, Citron, or Sudachi?
Yes! Open **Profiles → External Emulator Sync** to detect existing installs and import keys, firmware, and per-title saves with one click, or back up/restore any title's save folder as a ZIP archive under **Content → Properties**.

---

## Common Issues & Fixes

### "Keys: Missing" or "FW: Missing" in the status bar
- Open **Settings → System** and install both `prod.keys` and your firmware ZIP/folder.
- Alternatively, pass `--keys <dir> --firmware <dir>` via CLI.
- Ensure `prod.keys` is not empty and matches your firmware's master key generation.

### Black screen or slow first boot on a new game
- First launch compiles the title's guest AArch64 blocks into the native PPTC cache (`pptc.bin`) and Maxwell shaders into `vulkan_pso.bin`. Subsequent warm launches reload both caches in milliseconds.
- Verify your GPU driver is up to date (Vulkan 1.2+ required for the Vulkan backend; Intel Arc/Iris Xe, NVIDIA GeForce, and AMD Radeon drivers all support `VK_EXT_graphics_pipeline_library`).

### Corrupted PPTC or shader cache after a major update
- Open **Library → Properties** for the affected title and click **Purge PPTC Cache** or **Purge Shader Cache**, or purge globally under **Settings → CPU / Graphics**.

### Collecting Logs for Bug Reports
Run SwitchEmu from a terminal with `RUST_LOG=info` (or `RUST_LOG=ryujinx_hle=debug`) and attach the log along with your OS, GPU driver version, firmware version, and Title ID when opening an issue on [GitHub Issues](https://github.com/RandyNorthrup/ryujinx-rust/issues/new/choose).
