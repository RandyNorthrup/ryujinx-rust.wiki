<p align="center">
  <img src="images/banner.png" alt="SwitchEmu — Rust Nintendo Switch &amp; Switch 2 Emulator" width="100%" />
</p>

Welcome to the official **SwitchEmu (`ryujinx-rust`)** Wiki!

**SwitchEmu `v0.3.0`** is a high-performance, full-stack **Nintendo Switch & Nintendo Switch 2 (`Ounce` / Tegra T239)** emulator written from the ground up in Rust (31 workspace crates, Rust Edition 2024), combining our **ARMeilleure** AArch64/AArch32 Cranelift JIT, **Maxwell & Ampere (`SM_86`) GPU + SPIR-V/GLSL shader translator** (20,732/20,732 retail shaders), modern **Vulkan (`GPL` + `EDS1`/`EDS2` + `VK_EXT_conditional_rendering` + cross-frame persistent descriptors) & OpenGL 4.6** backends, **Horizon OS kernel & 115+ HOS services** (Switch 1 Firmware 23.6.0 & Switch 2 Ounce Firmware, automatic bundled `Patch` CNMT loading on revised retail XCI cartridges, real save `--import-save`/`--inspect-save`, Switch 1 & 2 `dmnt:cht` cheat archive), a native **`iced` 0.14** desktop interface + **Switch 2 Big Picture Mode (`--big-picture`)**, and our live edge-hosted **[Compatibility Portal](https://compat.switchemu.dev)** (**25,394-game catalog with official box art, honest Lichii tiers, 119 verified titles**).

---

## Quick Navigation

| Guide | What You'll Find |
|---|---|
| **[Getting Started](Getting-Started)** | System requirements, verified Linux/Windows releases, building from source, Switch 1/2 keys & firmware, `--big-picture` & `--verify-rom` |
| **[User Guide & Controls](User-Guide-and-Controls)** | Switch 2 Big Picture Mode, Desktop GUI, Updates/DLC/Mods/Cheats, save migration, Joy-Con 2 Optical Mouse (`F12`), hotkeys (`F1`–`F12`) & Compatibility Reporter |
| **[Graphics & Performance Tuning](Graphics-and-Performance-Tuning)** | Vulkan GPL/EDS1/2/Conditional Rendering, cross-frame persistent descriptors (`0.33` allocs/f), Ampere Mesh/`HMMA`/BDA/Sparse textures, FSR/AA, PPTC & presets |
| **[Architecture & Crates](Architecture-and-Crates)** | 31-crate workspace topology, Mermaid system diagram, Maxwell + Ampere shader compiler verification & live Compat Portal architecture |
| **[Compatibility & Benchmarks](Compatibility-and-Benchmarks)** | Certified `v0.3.0` **live 3D in-game under stress** benchmarks, head-to-head vs Ryubing Canary 1.4.8, **119 / 119 verified library (`102 S1 + 17 S2`)** & live 3D gallery |
| **[Security, Compliance & Mirrors](Security-Compliance-and-Mirrors)** | OpenSSF Best Practices (`#18269`), CodeQL, Scorecard, ASan/Coverage, Sigstore provenance, Compat Portal & 3-provider Git/Wiki/Release mirrors |
| **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** | Switch 1/2 keys & firmware matching, `--verify-rom`, cache purging, driver tips & bug-report log collection |

---

## Live Screenshots (`v0.3.0` — Zero Title-Screen Policy)

<table>
  <tr>
    <td width="50%" align="center">
      <img src="images/big-picture-ui.jpg" alt="SwitchEmu v0.3.0 Switch 2 Big Picture Mode" width="100%" /><br/>
      <sub><strong>Switch 2 Big Picture Mode (<code>--big-picture</code>)</strong> — Controller-first HOME carousel, S1/S2 dock &amp; overlays</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/compat-portal.jpg" alt="SwitchEmu Live Compatibility Portal" width="100%" /><br/>
      <sub><strong>Live Compatibility Portal (<a href="https://compat.switchemu.dev">compat.switchemu.dev</a>)</strong> — 25,394-game catalog with official box art, honest Lichii tiers, 119 tested titles &amp; cheat archive</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/s2-fast-fusion.jpg" alt="Fast Fusion (Switch 2)" width="100%" /><br/>
      <sub><strong>Fast Fusion (Switch 2)</strong> — Live 1080p 455 MPH anti-gravity racing (deferred NaN fixed)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/s2-splatoon-raiders.jpg" alt="Splatoon Raiders (Switch 2)" width="100%" /><br/>
      <sub><strong>Splatoon Raiders (Switch 2)</strong> — Native 4K (<strong>56.4 FPS</strong> p50, sRGB→Linear fixed)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/game-hades.jpg" alt="Hades — Live Tartarus Combat" width="100%" /><br/>
      <sub><strong>Hades</strong> — 59.84 FPS Sw • <strong>144.08 FPS</strong> Unb (2.40× Switch HW)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-lego-sw.jpg" alt="LEGO Star Wars: The Skywalker Saga" width="100%" /><br/>
      <sub><strong>LEGO Star Wars: Skywalker Saga</strong> — Locked <strong>30.00 FPS</strong> (<strong>0.061 ms</strong> jit, 8,010 frames)</sub>
    </td>
  </tr>
</table>

---

## Official Mirrors & Live Services

This Wiki and every Release are automatically mirrored between GitHub, our self-hosted Forgejo instance, and Cloudflare Artifacts so documentation and binaries stay online with zero single points of failure:

- **Discord Community**: https://discord.gg/UJwzDaa5aY (`#support`, `#bug-reports`, `#crash-dumps`, `#switch-2-discussion`, `#development`)
- **Compatibility Portal**: https://compat.switchemu.dev
- **Website**: https://switchemu.dev
- **GitHub**: https://github.com/RandyNorthrup/ryujinx-rust ([Wiki](https://github.com/RandyNorthrup/ryujinx-rust/wiki) · [Releases](https://github.com/RandyNorthrup/ryujinx-rust/releases))
- **Self-Hosted Forgejo**: https://git.switchemu.dev/RandyNorthrup/ryujinx-rust ([Wiki](https://git.switchemu.dev/RandyNorthrup/ryujinx-rust/wiki) · [Releases](https://git.switchemu.dev/RandyNorthrup/ryujinx-rust/releases))
