<p align="center">
  <img src="images/banner.png" alt="SwitchEmu — Rust Nintendo Switch Emulator" width="100%" />
</p>

Welcome to the official **SwitchEmu (`ryujinx-rust`)** Wiki!

**SwitchEmu** is a high-performance, full-stack Nintendo Switch emulator written in Rust (31 workspace crates, Rust Edition 2024), combining our **ARMeilleure** AArch64/AArch32 Cranelift JIT, **Maxwell GPU + 100%-certified SPIR-V/GLSL shader translator**, modern **Vulkan (`GPL` + `EDS1`/`EDS2` + `VK_EXT_conditional_rendering`) & OpenGL 4.6** backends, **Horizon OS kernel & 115 HOS services** (up to Firmware 23.6.0), and a native **`iced` 0.14** desktop interface.

---

## Quick Navigation

| Guide | What You'll Find |
|---|---|
| **[Getting Started](Getting-Started)** | System requirements, downloading verified releases, building from source (Linux/Windows), installing keys & firmware |
| **[User Guide & Controls](User-Guide-and-Controls)** | Desktop GUI walkthrough, Updates/DLC/Mods/Cheats, save backup & external emulator import, live hotkeys (`F1`–`F11`) |
| **[Graphics & Performance Tuning](Graphics-and-Performance-Tuning)** | Vulkan GPL/EDS1/2/Conditional Rendering, resolution scaling, FSR/FXAA/SMAA, PPTC JIT cache, VSync modes & hardware presets |
| **[Architecture & Crates](Architecture-and-Crates)** | 31-crate workspace topology, Mermaid system diagram, shader compiler corpus verification |
| **[Compatibility & Benchmarks](Compatibility-and-Benchmarks)** | Certified `v0.2.2` **live 3D in-game under stress** benchmarks, head-to-head vs Ryubing Canary 1.4.8, 99/99 verified library & live gameplay gallery |
| **[Security, Compliance & Mirrors](Security-Compliance-and-Mirrors)** | OpenSSF Best Practices (`#18269`), CodeQL, Scorecard, ASan/Coverage, Sigstore provenance & 3-provider Git/Wiki/Release mirrors |
| **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** | Keys/firmware matching, cache purging, driver tips & bug-report log collection |

---

## Live Screenshots (`v0.2.2` — Zero Title-Screen Policy)

<table>
  <tr>
    <td width="50%" align="center">
      <img src="images/gui-library.png" alt="SwitchEmu Desktop Library" width="100%" /><br/>
      <sub><strong>Desktop Library</strong> — Real Switch box art, badges &amp; retro SE branding</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/gui-about.png" alt="SwitchEmu Profiles and About" width="100%" /><br/>
      <sub><strong>Profiles, Sync &amp; About</strong> — Virtual Amiibo, external save sync &amp; diagnostics</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/game-hades.jpg" alt="Hades — Live Tartarus Combat" width="100%" /><br/>
      <sub><strong>Hades</strong> — 59.84 FPS Sw • <strong>144.08 FPS</strong> Unb (2.40× Switch HW)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-metroid.jpg" alt="Metroid Prime Remastered — 1st-Person Visor Combat" width="100%" /><br/>
      <sub><strong>Metroid Prime Remastered</strong> — <strong>59.86 FPS</strong> Sw (2.50 ms jit) • <strong>91.76 FPS</strong> Unb (1.53× HW)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/game-witcher3.jpg" alt="The Witcher 3 Complete — Live Velen Mounted Combat" width="100%" /><br/>
      <sub><strong>The Witcher 3 Complete</strong> — 28.81 FPS Sw • <strong>40.21 FPS</strong> Unb (1.34× HW)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-mk8d.jpg" alt="Mario Kart 8 Deluxe — Live 12-Kart Stadium Race" width="100%" /><br/>
      <sub><strong>Mario Kart 8 Deluxe</strong> — 53.63 FPS Sw • <strong>69.70 FPS</strong> Unb (<strong>1.16× HW</strong>, AArch32)</sub>
    </td>
  </tr>
</table>

---

## Official Mirrors

This Wiki and every Release are automatically mirrored between GitHub, our self-hosted Forgejo instance, and Cloudflare Artifacts so documentation and binaries stay online with zero single points of failure:

- **Website**: https://switchemu.dev
- **GitHub**: https://github.com/RandyNorthrup/ryujinx-rust ([Wiki](https://github.com/RandyNorthrup/ryujinx-rust/wiki) · [Releases](https://github.com/RandyNorthrup/ryujinx-rust/releases))
- **Self-Hosted Forgejo**: https://git.switchemu.dev/RandyNorthrup/ryujinx-rust ([Wiki](https://git.switchemu.dev/RandyNorthrup/ryujinx-rust/wiki) · [Releases](https://git.switchemu.dev/RandyNorthrup/ryujinx-rust/releases))
