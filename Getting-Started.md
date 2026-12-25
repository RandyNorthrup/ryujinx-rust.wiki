# Getting Started: Install SwitchEmu on Windows or Linux

<p align="center">
  <img src="images/banner.png" alt="SwitchEmu Banner" width="760" />
</p>

This guide walks through installing or building **SwitchEmu (`ryujinx-rust` `v0.5.0`)**, installing your legally dumped Nintendo Switch / Switch 2 keys and firmware, and launching your first title in Desktop Mode, Auto-Tune (`--auto-tune`), Native 4K (`--native-4k`), or Switch 2 Big Picture Mode. Before you begin, check how your game runs in the **[SwitchEmu compatibility database](https://compat.switchemu.dev/games/tested)**. For a short overview of the project, see **[switchemu.dev](https://switchemu.dev)**.

> **Legal Notice:** SwitchEmu contains zero copyrighted Nintendo code, firmware, cryptographic keys, or game files. You must dump `prod.keys`, `title.keys`, system firmware, and game titles from your own Nintendo Switch / Switch 2 hardware.

---

## SwitchEmu System Requirements (Windows and Linux)

| Component | Minimum | Recommended |
|---|---|---|
| **Operating System** | Windows 10/11 (64-bit), Linux x86_64 (glibc 2.31+) | Windows 11 64-bit / Ubuntu 24.04 LTS |
| **CPU** | 64-bit x86_64 or AArch64 (4+ threads) | 8+ threads with AVX2 / NEON |
| **GPU** | Vulkan 1.2+ or OpenGL 4.6+ | Vulkan 1.3+ with `VK_EXT_graphics_pipeline_library` (GPL) & `EDS1`/`EDS2` |
| **RAM** | 8 GiB | 16 GiB+ (recommended for Switch 2 titles) |
| **Rust Toolchain (source build)** | Rust 1.85+ (MSRV, Edition 2024) | Rust 1.100.1 (`rust-toolchain.toml`) |

---

## Option 1: Download SwitchEmu for Windows or Linux

Prebuilt **Linux (`x86_64`)** and **Windows (`x86_64`, self-contained `.zip`)** binaries, SPDX 2.3 SBOMs, SHA-256 checksums, and Sigstore build provenance attestations are published atomically on every tagged release:

- **GitHub Releases**: https://github.com/RandyNorthrup/ryujinx-rust/releases
- **Self-Hosted Forgejo Releases**: https://git.switchemu.dev/RandyNorthrup/ryujinx-rust/releases

Verify any release artifact before running:

```bash
sha256sum -c SHA256SUMS.txt
gh attestation verify ryujinx-rust-linux-x86_64.tar.gz --owner RandyNorthrup
gh attestation verify ryujinx-rust-windows-x86_64.zip --owner RandyNorthrup
```

---

## Option 2: Build SwitchEmu from Source with Cargo

### Ubuntu and Debian Build Prerequisites

```bash
sudo apt-get update
sudo apt-get install -y \
  pkg-config cmake clang libclang-dev \
  libasound2-dev libopus-dev libzstd-dev libudev-dev \
  libgtk-3-dev libxkbcommon-dev \
  libavcodec-dev libavformat-dev libavutil-dev libswscale-dev \
  libavfilter-dev libavdevice-dev libswresample-dev
```

### Windows Build Prerequisites

- Visual Studio Build Tools 2022+ (Desktop development with C++)
- LLVM/Clang (`LIBCLANG_PATH`), CMake, Ninja, `pkg-config`, `vcpkg` (`opus`, `zstd`, `pkgconf`), FFmpeg 8.1 LGPL shared libs, and Vulkan SDK (or Vulkan-capable GPU driver)
- Rust toolchain (`rustup` targeting `x86_64-pc-windows-msvc`)

### Clone and Build ryujinx-rust

Clone from either the primary GitHub repository or the self-hosted Forgejo mirror:

```bash
# Primary (GitHub)
git clone https://github.com/RandyNorthrup/ryujinx-rust.git
# Or self-hosted mirror (git.switchemu.dev)
# git clone https://git.switchemu.dev/RandyNorthrup/ryujinx-rust.git

cd ryujinx-rust
cargo build --release --locked -p ryujinx --bin ryujinx-rust -p ryujinx-shader-tools
```

Compiled release binaries are written to:
- `target/release/ryujinx-rust` (`ryujinx-rust.exe` on Windows)
- `target/release/ryujinx-shader-tools` (`ryujinx-shader-tools.exe` on Windows)

---

## Install prod.keys and Switch / Switch 2 Firmware

### Install Keys and Firmware in the App (Recommended)

1. Launch `./target/release/ryujinx-rust` (Desktop Mode) or `./target/release/ryujinx-rust --big-picture` (Switch 2 Big Picture Mode).
2. Open **Settings → System** (or **Profiles → External Emulator Sync** to one-click import keys, firmware, and saves from an existing Ryujinx/Yuzu/Eden/Citron/Sudachi install).
3. Click **Install Keys (`prod.keys`)** and select your dumped Switch 1 / Switch 2 `prod.keys` (and `title.keys` if present).
4. Click **Install Firmware (ZIP)** or **Install Firmware (Directory)** and select your matching Switch 1 (up to **23.6.0+**) or Switch 2 (`Ounce`) firmware archive.
5. Open **Library → Add Folder** and point SwitchEmu at your `.nsp`, `.xci`, `.nsz`, `.nup`, or `.nro` directories.

<p align="center">
  <img src="images/big-picture-ui.jpg" alt="SwitchEmu Big Picture Mode with a row of Switch games" width="760" />
</p>

### Launch Games and Set Keys from the Command Line

```bash
# Launch Switch 2 Big Picture Mode
./target/release/ryujinx-rust --big-picture

# Auto-adjust settings for your GPU & VRAM toward 30 / 60 / 120 / 144 Hz
./target/release/ryujinx-rust --auto-tune --auto-target-fps 60 /path/to/game.nup

# Boot a Switch 1 or Switch 2 (.nup) title in true Native 4K (3840x2160) & 120 Hz pacing
./target/release/ryujinx-rust --native-4k --vsync-mode custom --custom-refresh-rate 120 /path/to/game.nup

# Verify ROM / NCA container integrity before launching
./target/release/ryujinx-rust --verify-rom /path/to/game.nsp

# Boot a Switch 1 or Switch 2 (.nup) title directly with explicit keys/firmware/update
./target/release/ryujinx-rust \
  --keys /path/to/keys \
  --firmware /path/to/firmware \
  --update /path/to/update.nsp \
  /path/to/game.nsp
```

### SwitchEmu Data Folder Layout

```text
<data-dir>/
├── Config.json                 # Global emulator configuration
├── system/
│   ├── prod.keys               # Console cryptographic keys (Switch 1 & Switch 2)
│   ├── title.keys              # Optional title keys
│   ├── Profiles.json           # Switch user profiles
│   └── fw_boot_cache.bin       # Fast-boot firmware cache
├── bis/system/Contents/        # Installed Horizon OS firmware NCAs
├── bis/user/save/              # Switch save data (per-title)
├── games/<title_id>/
│   ├── cache/cpu/pptc_*.bin    # Versioned native AArch64 PPTC JIT caches
│   ├── cache/shader/           # Persistent Vulkan PSO & SPIR-V caches
│   ├── mods/                   # Atmosphère ExeFS IPS & LayeredFS mods
│   └── cheats/                 # Atmosphère cheats & PCHTXT patches
└── screenshots/                # F8 PNG screenshots
```
