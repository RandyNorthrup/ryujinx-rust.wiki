<p align="center">
  <img src="images/banner.png" alt="SwitchEmu — Rust Nintendo Switch Emulator" width="100%" />
</p>

Welcome to the official **SwitchEmu (`ryujinx-rust`)** Wiki!

**SwitchEmu** is a high-performance, full-stack Nintendo Switch emulator written in Rust (31 workspace crates, Rust Edition 2024), combining our **ARMeilleure** AArch64/AArch32 Cranelift JIT, **Maxwell GPU + 100%-certified SPIR-V/GLSL shader translator**, modern **Vulkan (`GPL` + `EDS1`/`EDS2`) & OpenGL 4.6** backends, **Horizon OS kernel & 115 HOS services** (up to Firmware 23.6.0), and a native **`iced` 0.14** desktop interface.

---

## Quick Navigation

| Guide | What You'll Find |
|---|---|
| **[Getting Started](Getting-Started)** | System requirements, downloading verified releases, building from source (Linux/Windows), installing keys & firmware |
| **[User Guide & Controls](User-Guide-and-Controls)** | Desktop GUI walkthrough, Updates/DLC/Mods/Cheats, save backup & external emulator import, live hotkeys (`F1`–`F11`) |
| **[Graphics & Performance Tuning](Graphics-and-Performance-Tuning)** | Vulkan GPL/EDS1/2, resolution scaling, FSR/FXAA/SMAA, PPTC JIT cache, VSync modes & hardware presets |
| **[Architecture & Crates](Architecture-and-Crates)** | 31-crate workspace topology, Mermaid system diagram, shader compiler corpus verification |
| **[Compatibility & Benchmarks](Compatibility-and-Benchmarks)** | Certified `v0.2.0` hardware-exactness & 6-emulator benchmarks, 84/84 verified library & live gameplay gallery |
| **[Security, Compliance & Mirrors](Security-Compliance-and-Mirrors)** | OpenSSF Best Practices (`#18269`), CodeQL, Scorecard, ASan/Coverage, Sigstore provenance & 3-provider Git/Wiki mirrors |
| **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** | Keys/firmware matching, cache purging, driver tips & bug-report log collection |

---

## Live Screenshots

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
      <img src="images/game-mk8d.jpg" alt="Mario Kart 8 Deluxe" width="100%" /><br/>
      <sub><strong>Mario Kart 8 Deluxe</strong> — 59.8 FPS / 16.9 ms P99 • 1.88s Warm TTFF</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-wonder.jpg" alt="Super Mario Bros. Wonder" width="100%" /><br/>
      <sub><strong>Super Mario Bros. Wonder</strong> — 59.2 FPS Switch • 112.2 FPS Unbounded • 2.26s TTFF</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/game-metroid.jpg" alt="Metroid Prime Remastered" width="100%" /><br/>
      <sub><strong>Metroid Prime Remastered</strong> — 0.72s Warm TTFF • 60.0 FPS Sw / 231.8 FPS Unb</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-hades.jpg" alt="Hades" width="100%" /><br/>
      <sub><strong>Hades</strong> — 4.63s Warm TTFF • 60.0 FPS Sw / 298.9 FPS Unbounded</sub>
    </td>
  </tr>
</table>

---

## Official Mirrors

This Wiki is automatically mirrored between GitHub, our self-hosted Forgejo instance, and Cloudflare Artifacts so documentation stays online with zero single points of failure:

- **Website**: https://switchemu.dev
- **GitHub**: https://github.com/RandyNorthrup/ryujinx-rust ([Wiki](https://github.com/RandyNorthrup/ryujinx-rust/wiki))
- **Self-Hosted Forgejo**: https://git.switchemu.dev/RandyNorthrup/ryujinx-rust ([Wiki](https://git.switchemu.dev/RandyNorthrup/ryujinx-rust/wiki))
