# Compatibility & Benchmarks

SwitchEmu (`ryujinx-rust`) is continuously benchmarked head-to-head against all five major Nintendo Switch emulators on identical hardware, identical ROMs + updates, identical Switch Firmware **23.6.0** & Keys **23.5.0**, and an explicit Vulkan present-timing layer (`VK_LAYER_RYU_bench`).

---

## Test Rig & Methodology

- **Host**: Windows 11 64-bit • Intel Core i9-12900HK • 31.8 GiB RAM • Intel Iris Xe Graphics (Vulkan 1.4.323, `GPL=true`, `EDS1=true`, `EDS2=true`, `VRAM_budget=true`)
- **Configuration**: 1× resolution scale, Docked (1080p), Vulkan backend, audio enabled (`cpal`), cold warmup followed by uncontested 20 s warm runs in both **`Unbounded`** and **`Switch` (30/60 Hz)** VSync modes.
- **Emulators Tested**:
  1. **SwitchEmu (`ryujinx-rust` v0.1.0)** — Rust native release build (fat LTO)
  2. **Ryubing Canary 1.4.8** — C# / .NET 10
  3. **Eden v0.2.1** — C++ Clang-PGO
  4. **Citron Stable x64** — C++
  5. **Sudachi 2026-11-26** — C++ Qt6
  6. **Yuzu EA-4176** — C++

---

## Pairwise Head-to-Head Summary (80 Warm Categories)

Across 8 flagship Switch titles × 2 VSync modes × 5 metrics (`Steady FPS`, `P99 frametime`, `Warm TTFF`, `Peak RAM`, `CPU ms/frame`):

| Competitor | SwitchEmu Strict Wins | Win Rate (incl. ties) | Key Strengths |
|---|---:|---:|---|
| **Ryubing Canary 1.4.8** | **73 / 80** (+2 ties) | **91.2% (93.8%)** | Faster boot, higher FPS, 1.6×–4.3× less RAM, 24/24 clean exits |
| **Citron Stable x64** | **62 / 80** (+1 tie) | **77.5% (78.8%)** | 1.8×–4.4× lower RAM, faster boot, tighter Switch pacing |
| **Yuzu EA-4176** | **61 / 80** (+1 tie) | **76.2% (77.5%)** | 100% RAM wins, faster boot, sweeps MK8D/Odyssey/Wonder/Metroid |
| **Sudachi 2026-11-26** | **60 / 80** (+1 tie) | **75.0% (76.2%)** | 100% RAM wins, faster TTFF across all titles |
| **Eden v0.2.1 Clang-PGO** | **58 / 80** (+2 ties) | **72.5% (75.0%)** | 100% RAM wins, 2×–4× lower footprint, faster boot on Z-A & Hades |
| **Composite Best-of-All-5** | **54 / 80** | **67.5%** | **16/16 Lowest RAM, 15/16 Fastest TTFF, 5 Full 5/5 Sweeps** |

---

## Flagship 8-Title Phase 4D Measurements (SwitchEmu Warm)

| Title | Unb Steady FPS | Unb P99 | Switch Steady FPS | Switch P99 | Warm TTFF | Peak RAM (Unb / Sw) |
|---|---:|---:|---:|---:|---:|---:|
| **Super Mario Odyssey** | **624.4 fps** | **3.0 ms** | **60.0 fps** | **16.9 ms** | **4.63 s** | **1,251 / 1,643 MB** |
| **Mario Kart 8 Deluxe** | **389.8 fps** | **6.3 ms** | 53.3 fps | 85.1 ms | **2.44 s** | **2,154 / 2,409 MB** |
| **Zelda: Breath of the Wild** | **317.2 fps** | **5.3 ms** | 14.6 fps | 1,267 ms* | **3.77 s** | **1,740 / 2,533 MB** |
| **Hades** | **238.5 fps** | 48.3 ms | **55.4 fps** | 57.8 ms | **4.98 s** | **3,184 / 3,426 MB** |
| **Red Dead Redemption** | **199.7 fps** | **6.7 ms** | **30.0 fps** | **33.7 ms** | **2.83 s** | **3,053 / 3,053 MB** |
| **Metroid Prime Remastered** | **136.7 fps** | **10.2 ms** | **60.0 fps** | **17.1 ms** | **0.74 s** | **1,410 / 1,406 MB** |
| **Super Mario Bros. Wonder** | **102.6 fps** | **15.8 ms** | **59.8 fps** | **17.0 ms** | **2.26 s** | **1,601 / 1,553 MB** |
| **Pokémon Legends: Z-A** | **78.2 fps** | **18.6 ms** | **23.4 fps** | 504.0 ms* | **6.17 s** | **2,407 / 2,437 MB** |

> \*First-seen 3D scene shader compilation spikes on Intel Iris Xe when transitioning past 2D title intros; subsequent visits reload directly from `vulkan_pso.bin`.

---

## Shader Corpus & Full Library Compatibility

- **Retail Maxwell Shader Corpus**: **20,732 / 20,732 (100.00%)** passing for both SPIR-V (`17.8 MB` RSS) and GLSL (`13.8 MB` RSS) across 67 retail Switch titles.
- **59-ROM Verification Matrix**: **57 / 57 valid base ROMs PASS (100.0%)** + **3 / 3 BKTR title updates**.

---

## Real Vulkan Capture Gallery

<table>
  <tr>
    <td width="50%" align="center">
      <img src="images/game-mk8d.jpg" alt="Mario Kart 8 Deluxe" width="100%" /><br/>
      <sub>Mario Kart 8 Deluxe (Vulkan 1× Docked)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-wonder.jpg" alt="Super Mario Bros. Wonder" width="100%" /><br/>
      <sub>Super Mario Bros. Wonder (Vulkan 1× Docked)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/game-metroid.jpg" alt="Metroid Prime Remastered" width="100%" /><br/>
      <sub>Metroid Prime Remastered (Vulkan 1× Docked)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-hades.jpg" alt="Hades" width="100%" /><br/>
      <sub>Hades (Vulkan 1× Docked)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/game-rdr.jpg" alt="Red Dead Redemption" width="100%" /><br/>
      <sub>Red Dead Redemption (Vulkan 1× Docked)</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/game-pokemon-za.jpg" alt="Pokémon Legends: Z-A" width="100%" /><br/>
      <sub>Pokémon Legends: Z-A (Vulkan 1× Docked)</sub>
    </td>
  </tr>
</table>
