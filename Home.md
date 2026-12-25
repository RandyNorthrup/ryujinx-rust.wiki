<p align="center">
  <img src="images/banner.png" alt="SwitchEmu — Rust Nintendo Switch &amp; Switch 2 Emulator" width="100%" />
</p>

# SwitchEmu Wiki: Nintendo Switch & Switch 2 Emulator Guides

Welcome to the official **SwitchEmu (`ryujinx-rust`)** Wiki! New here? See what SwitchEmu is at **[switchemu.dev](https://switchemu.dev)**, check your game in the **[compatibility database](https://compat.switchemu.dev)**, then follow **[Getting Started](Getting-Started)**.

**SwitchEmu `v0.5.0`** is a high-performance, full-stack **Nintendo Switch & Nintendo Switch 2 (`Ounce` / Tegra T239)** emulator written in Rust (31 workspace crates, Rust Edition 2024, MSRV 1.85), featuring true **Native 4K (`3840×2160`)** rendering (`--native-4k`), **Hardware-Aware Auto-Performance Tuning (`--auto-tune`, `--auto-target-fps <30|60|120|144>`)**, **Switch 2 `120 Hz` (`8.33 ms`)** refresh pacing + `120/144/240 Hz` presets, our **ARMeilleure** AArch64/AArch32 Cranelift JIT (`RYUPPTC7`), **Maxwell & Ampere (`SM_86`) GPU + SPIR-V/GLSL shader translator** (47,793 S1+S2 retail shaders verified), **5.1× AVX2 ASTC & 13–18× AVX2 BC7** texture kernels, modern **Vulkan (`GPL` + `EDS1`/`EDS2` + `VK_EXT_conditional_rendering` + `VK_NV_viewport_array2` + cross-frame persistent descriptors + 4 GiB low-VRAM RT/texture pool eviction + non-blocking LTO shutdown) & OpenGL 4.6** backends, **Horizon OS kernel & 115+ HOS services** (Switch 1 Firmware 23.6.0 & Switch 2 Ounce Firmware, automatic bundled `Patch` CNMT loading on revised retail XCI cartridges, real save `--import-save`/`--inspect-save`, Switch 1 & 2 `dmnt:cht` cheat archive), a native **`iced` 0.14** desktop interface + **Switch 2 Big Picture Mode (`--big-picture`)** with **"Star on GitHub"**, zero RustSec advisories (`cargo deny`), SSH-signed releases, and our live edge-hosted **[Compatibility Portal](https://compat.switchemu.dev)** (**25,394-game catalog with official box art, per-refresh-rate `30/60/120/144 Hz` quality-tier benchmarks, `119 / 119` tested titles Playable including `17 / 17` Switch 2**).

---

## SwitchEmu Setup, Controls, and Troubleshooting Guides

| Guide | What You'll Find |
|---|---|
| **[Getting Started](Getting-Started)** | System requirements, verified Linux/Windows releases, building from source, Switch 1/2 keys & firmware, `--big-picture` & `--verify-rom` |
| **[User Guide & Controls](User-Guide-and-Controls)** | Switch 2 Big Picture Mode, Desktop GUI, Updates/DLC/Mods/Cheats, save migration, Joy-Con 2 Optical Mouse (`F12`), hotkeys (`F1`–`F12`) & Compatibility Reporter |
| **[Graphics & Performance Tuning](Graphics-and-Performance-Tuning)** | Vulkan GPL/EDS1/2/Conditional Rendering, cross-frame persistent descriptors (`0.33` allocs/f), Ampere Mesh/`HMMA`/BDA/Sparse textures, FSR/AA, PPTC & presets |
| **[Architecture & Crates](Architecture-and-Crates)** | 31-crate workspace topology, Mermaid system diagram, Maxwell + Ampere shader compiler verification & live Compat Portal architecture |
| **[Compatibility & Benchmarks](Compatibility-and-Benchmarks)** | Certified `v0.5.0` **live 3D in-game under stress** multi-tier (`30/60/120/144 Hz`) benchmarks, head-to-head vs Ryubing Canary 1.4.8, tested Switch 1 & Switch 2 library & live 3D gallery |
| **[Security, Compliance & Mirrors](Security-Compliance-and-Mirrors)** | OpenSSF Best Practices (`#18269`), CodeQL, Scorecard, ASan/Coverage, Sigstore provenance, Compat Portal & 3-provider Git/Wiki/Release mirrors |
| **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** | Switch 1/2 keys & firmware matching, `--verify-rom`, cache purging, driver tips & bug-report log collection |

---

## SwitchEmu Screenshots: Switch 2 and Switch 1 Games in Native 4K (`v0.5.0`)

<table>
  <tr>
    <td width="50%" align="center">
      <img src="images/big-picture-ui.jpg" alt="SwitchEmu Big Picture Mode with a row of Switch games" width="100%" /><br/>
      <sub><strong>Switch 2 Big Picture Mode (<code>--big-picture</code>)</strong> — Controller-first HOME carousel, <code>DOCKED 4K</code> &amp; <code>120/144/240 Hz</code></sub>
    </td>
    <td width="50%" align="center">
      <img src="images/compat-portal.jpg" alt="SwitchEmu Live Compatibility Portal" width="100%" /><br/>
      <sub><strong>Live Compatibility Portal (<a href="https://compat.switchemu.dev">compat.switchemu.dev</a>)</strong> — 25,394-game catalog, <strong>17/17 Switch 2 Playable</strong>, dual-GPU 4K reports &amp; cheat archive</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/s2-kirby-air.jpg" alt="Kirby Air Riders (Switch 2) — Native 4K Floria Fields" width="100%" /><br/>
      <sub><strong>Kirby Air Riders (Switch 2)</strong> — Native 4K Floria Fields (<strong>17/17 Switch 2 Playable!</strong>)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/s2-fast-fusion.jpg" alt="Fast Fusion (Switch 2) — Native 4K Racing" width="100%" /><br/>
      <sub><strong>Fast Fusion (Switch 2)</strong> — Native 4K • <strong>49.70 FPS</strong> steady (GTX 1650 Linux, 5.04 ms jit)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/game-plza.jpg" alt="Pokémon Legends: Z-A — Lumiose City & Prism Tower Fixed" width="100%" /><br/>
      <sub><strong>Pokémon Legends: Z-A</strong> — Multi-range VB/IB/UBO fix (100% Lumiose/Train geometry fixed!)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-lego-sw.jpg" alt="LEGO Star Wars: The Skywalker Saga — Native 4K" width="100%" /><br/>
      <sub><strong>LEGO Star Wars: Skywalker Saga</strong> — Native 4K Ahch-To PBR • <strong>29.07 FPS</strong> (33.33 ms p50)</sub>
    </td>
  </tr>
</table>

---

## SwitchEmu Website, Compatibility Database, Downloads, and Mirrors

This Wiki and every Release are automatically mirrored between GitHub, our self-hosted Forgejo instance, and Cloudflare Artifacts so documentation and binaries stay online with zero single points of failure:

- **Discord Community**: https://discord.gg/UJwzDaa5aY (`#support`, `#bug-reports`, `#crash-dumps`, `#switch-2-discussion`, `#development`)
- **Compatibility Portal**: https://compat.switchemu.dev
- **Website**: https://switchemu.dev
- **GitHub**: https://github.com/RandyNorthrup/ryujinx-rust ([Wiki](https://github.com/RandyNorthrup/ryujinx-rust/wiki) · [Releases](https://github.com/RandyNorthrup/ryujinx-rust/releases))
- **Self-Hosted Forgejo**: https://git.switchemu.dev/RandyNorthrup/ryujinx-rust ([Wiki](https://git.switchemu.dev/RandyNorthrup/ryujinx-rust/wiki) · [Releases](https://git.switchemu.dev/RandyNorthrup/ryujinx-rust/releases))
