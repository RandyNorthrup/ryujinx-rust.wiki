# Compatibility & Benchmarks (`v0.2.2`)

> **Zero Title-Screen Policy**: Every single benchmark figure and flagship screenshot on this page is measured **strictly inside live 3D in-game gameplay under active scripted movement, combat, racing, and 360° camera stress** (`--bench-start-ms` / `--frametime-csv` / `tools/stress_scripts/`), excluding all boot screens, title menus, loading bars, and intros. Every measurement window is backed by **3+ visually inspected in-window screenshots** confirming 100% live 3D gameplay with zero rendering artifacts.

---

## Test Rig & Methodology

- **Host**: Windows 11 64-bit • Intel Core i9-12900HK • 31.8 GiB RAM • **Intel Iris Xe Integrated GPU** (Vulkan 1.4.323, `GPL=true`, `EDS1=true`, `EDS2=true`, `VK_EXT_conditional_rendering=true`, `VK_KHR_push_descriptor=true`, `VRAM_budget=true`, HW ASTC LDR)
- **System & Build**: Switch Firmware **23.6.0** & Keys **23.5.0**, **1× Docked (1080p)**, Vulkan backend (`skip_draw_while_compiling = false` for 100% visual accuracy), Fat-LTO `v0.2.2` release (`lto = "fat"`, `codegen-units = 1`), warm PPTC & shader cache, active HOS DSP audio synthesis (`--audio-backend dummy` muted host output), sequential per-title uncontested runs.
- **Telemetry**: Per-frame present intervals recorded strictly inside active gameplay windows (`steady_fps`, `p50_ms`, `p95_ms`, `p99_ms`, `low_1pct_fps = 1000 / p99_ms`, `jitter_ms`, OS `peak_ram_mb`, and exit code `rc`). Head-to-head runs use the identical explicit Vulkan present-timing layer (`VK_LAYER_RYU_bench`).

---

## `v0.2.2` 8-Title Flagship Live 3D In-Game Certification

**16 / 16 (100.0%)** clean exits (`rc = 0`, zero crashes), with **7 / 8** flagship heavy 3D titles now surpassing real Switch hardware (30/60 Hz) on an integrated Intel Iris Xe GPU (every single flagship faster than `v0.2.1` by `+6.0%` to `+31.7%`):

| Flagship Title (Live 3D Stress Scene) | Switch HW Target | Switch VSync FPS (P50 / P99 / Jitter) | Unbounded FPS (P50 / P99 / 1% Low / Jitter) | vs Switch HW | Peak RAM (`Sw` / `Unb`) |
|---|---:|---:|---:|---:|---:|
| **Hades** *(v1.0.38290, Tartarus live combat)* | 60 Hz | **59.84 FPS** (`16.66` / `16.81` / `2.94 ms`) | **144.08 FPS** (`6.24` / `15.80 ms` / **`63.28`** / **`2.56 ms`**) | **2.40×** | `5,111` / `5,146 MB` |
| **Metroid Prime Remastered** *(Frigate Orpheon 1st-person visor combat)* | 60 Hz | **59.86 FPS** (`16.67` / `24.28` / **`2.50 ms`**) | **91.76 FPS** (`9.85` / `18.70 ms` / **`53.48`** / **`2.75 ms`**) | **1.53×** | `4,695` / `5,058 MB` |
| **Super Mario Odyssey** *(Cap Kingdom 3D exploration + jumps)* | 60 Hz | **58.00 FPS** (`16.67` / `23.37` / `9.65 ms`) | **83.20 FPS** (`11.40` / `18.98 ms` / **`52.67`** / **`2.25 ms`**) | **1.39×** | `5,524` / `5,440 MB` |
| **The Witcher 3: Wild Hunt Complete** *(Velen mounted combat + 360° camera)* | 30 Hz | **28.81 FPS** (`33.33` / `37.71` / `42.89 ms`) | **40.21 FPS** (`22.51` / `32.03 ms` / **`31.22`** / `51.09 ms`) | **1.34×** | `7,171` / `7,181 MB` |
| **Super Smash Bros. Ultimate** *(v13.0.4 BKTR, live 3D combat)* | 60 Hz | **55.67 FPS** (`16.67` / `62.31` / `15.45 ms`) | **79.80 FPS** (`8.80` / `85.81 ms` / `11.65` / `42.60 ms`) | **1.33×** | `6,070` / `6,610 MB` |
| **Super Mario Bros. Wonder** *(Flower Kingdom active platforming)* | 60 Hz | **55.33 FPS** (`16.67` / `33.36` / **`4.63 ms`**) | **74.29 FPS** (`13.15` / `19.68 ms` / **`50.81`** / **`2.08 ms`**) | **1.24×** | `3,929` / `3,953 MB` |
| **Mario Kart 8 Deluxe** *(v3.0.1 BKTR AArch32, 12-kart Stadium race)* | 60 Hz | **53.63 FPS** (`16.69` / `29.71` / `16.18 ms`) | **69.70 FPS** (`13.28` / `22.83 ms` / **`43.80`** / **`3.00 ms`**) | **1.16×** | `4,444` / `4,395 MB` |
| **Zelda: Breath of the Wild** *(Shrine of Resurrection + 360° camera)* | 30 Hz | **26.31 FPS** (`35.59` / `50.36` / **`6.54 ms`**) | **25.64 FPS** (`38.48` / `53.15 ms` / `18.82` / `10.00 ms`) | 0.88× *(iGPU)* | `4,574` / `4,671 MB` |

---

## Live 3D In-Game Head-to-Head vs Ryubing Canary 1.4.8

Measured sequentially on the identical i9-12900HK + Intel Iris Xe system (`1× Docked Vulkan`, warm cache, `Dummy` audio, `VK_LAYER_RYU_bench`, 3+ screenshots visually inspected strictly inside each live gameplay window):

| Flagship Title (Live 3D Scene) | SwitchEmu `v0.2.2` | Ryubing Canary 1.4.8 | Key Advantage |
|---|---:|---:|---|
| **Hades** *(Unbounded, Tartarus)* | **144.08 FPS** • **`6.24 ms` P50** • **`63.28` 1% low** • **5,146 MB** | 99.35 FPS • `9.78 ms` P50 • `38.61` 1% low • 7,074 MB | **+45.0% faster, -1.9 GB RAM** |
| **Super Smash Bros. Ultimate** *(Unbounded, live combat)* | **79.80 FPS** • **`18.47 ms` P95** • **`11.65` 1% low** | 55.78 FPS • `47.09 ms` P95 • `7.19` 1% low | **+43.1% faster, 2.55× tighter P95, +62.0% 1% low** |
| **Metroid Prime Remastered** *(Unbounded, 1st-person visor)* | **91.76 FPS** • **Spotless PBR Arm Cannon** • **5,058 MB** | 98.46 FPS • **Pitch-black Arm Cannon bug** • 6,917 MB | **Visual exactness win + -1.9 GB RAM** |
| **Super Mario Bros. Wonder** *(Unbounded, Flower Kingdom)* | **74.29 FPS** • **`2.08 ms` jit** • **3,953 MB** | 80.23 FPS • `2.70 ms` jit • 6,633 MB | **1.30× lower jitter, -2.7 GB (1.68× less) RAM** |
| **Mario Kart 8 Deluxe v3.0.1** *(Unbounded, 12-kart race)* | **69.70 FPS** • **Spotless 12-kart PBR** • **`3.00 ms` jit** | **CRASH** (`0xE0434352`: invalid mem `0x3000`, 2/2 runs) | **100% stable + 1.16× Switch HW vs 2/2 crash** |
| **Zelda: Breath of the Wild** *(Switch / Unb, Shrine stress)* | **26.31 / 25.64 FPS** • **`4,574 MB`** • **`rc = 0`** | **CRASH** (`0xE0434352`: `RequestDeferredByUser` warm; cold 7,873 MB / `24.67 ms` jit) | **100% stable, -3.2 GB RAM, 2.5×+ tighter pacing** |

> **Transparency Note**: Competitor runs where Ryubing did not advance past title menus/cutscenes (*The Witcher 3* and *Super Mario Odyssey*) are omitted rather than violating our Zero Title-Screen Policy.

---

## Shader Corpus & Full Library Compatibility (`99 / 99`)

- **Retail Maxwell Shader Corpus**: **20,732 / 20,732 (100.00%, 0 failed)** passing for **both SPIR-V (Vulkan) and GLSL (OpenGL)** across 67 retail Switch titles.
- **Full Verified Library**: **99 / 99 (100.0%)** visually verified Switch titles (**0 open regressions**), including all 15 titles added and verified in `v0.2.2`: *Astral Chain*, *Bayonetta 2*, *Cuphead*, *Fast RMX*, *Final Fantasy XII: The Zodiac Age*, *Hyrule Warriors: Age of Calamity*, *The Legend of Zelda: Skyward Sword HD*, *Mario + Rabbids: Sparks of Hope*, *Minecraft (v1.26.52)*, *Monster Hunter Stories 2*, *NieR: Automata*, *No Man's Sky*, *Paper Mario: The Origami King*, *Portal (+ v1.0.3)*, and *Resident Evil 5 (+ v196608)*.

---

## Real Vulkan Live 3D Gameplay Gallery (`v0.2.2`)

All flagship captures below are taken strictly inside the active live 3D in-game stress windows on **Intel Iris Xe (Vulkan 1.4.323, 1× Docked)**, plus our verified *Minecraft v1.26.52* 6-face Overworld cubemap render:

<table>
  <tr>
    <td width="50%" align="center">
      <img src="images/game-hades.jpg" alt="Hades — Live Tartarus Combat" width="100%" /><br/>
      <sub><strong>Hades</strong> — 59.84 FPS Sw • <strong>144.08 FPS</strong> Unb (2.40× HW)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-metroid.jpg" alt="Metroid Prime Remastered — 1st-Person Visor Combat" width="100%" /><br/>
      <sub><strong>Metroid Prime Remastered</strong> — <strong>59.86 FPS</strong> Sw (2.50 ms jit) • <strong>91.76 FPS</strong> Unb (1.53× HW)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/game-odyssey.jpg" alt="Super Mario Odyssey — Cap Kingdom Live 3D" width="100%" /><br/>
      <sub><strong>Super Mario Odyssey</strong> — 58.00 FPS Sw • <strong>83.20 FPS</strong> Unb (1.39× HW)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-wonder.jpg" alt="Super Mario Bros. Wonder — Flower Kingdom Live" width="100%" /><br/>
      <sub><strong>Super Mario Bros. Wonder</strong> — 55.33 FPS Sw • <strong>74.29 FPS</strong> Unb (1.24× HW)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/game-smash.jpg" alt="Super Smash Bros. Ultimate — Live Combat" width="100%" /><br/>
      <sub><strong>Super Smash Bros. Ultimate</strong> — 55.67 FPS Sw • <strong>79.80 FPS</strong> Unb (1.33× HW)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-mk8d.jpg" alt="Mario Kart 8 Deluxe — Live 12-Kart Stadium Race" width="100%" /><br/>
      <sub><strong>Mario Kart 8 Deluxe</strong> — 53.63 FPS Sw • <strong>69.70 FPS</strong> Unb (<strong>1.16× HW</strong>, AArch32)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/game-witcher3.jpg" alt="The Witcher 3 Complete — Live Velen Mounted Combat" width="100%" /><br/>
      <sub><strong>The Witcher 3 Complete</strong> — 28.81 FPS Sw • <strong>40.21 FPS</strong> Unb (1.34× HW)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-botw.jpg" alt="Zelda: Breath of the Wild — Live Shrine of Resurrection" width="100%" /><br/>
      <sub><strong>Zelda: Breath of the Wild</strong> — <strong>26.31 FPS</strong> Sw (+28.9%) • <strong>25.64 FPS</strong> Unb</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="images/game-minecraft.jpg" alt="Minecraft v1.26.52 — Full 6-Face Overworld Cubemap Panorama" width="60%" /><br/>
      <sub><strong>Minecraft (v1.26.52)</strong> — Full 6-face Overworld cubemap panorama &amp; Maxwell RT-layer exactness (99/99 verified)</sub>
    </td>
  </tr>
</table>
