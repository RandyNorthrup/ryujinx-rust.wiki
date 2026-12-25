# SwitchEmu Architecture: Rust Crates, AArch64 JIT, and GPU Emulation

SwitchEmu (`ryujinx-rust` `v0.5.0`) is organized as a modular **31-crate Rust workspace** (Rust Edition 2024, MSRV 1.85) with strict workspace lints (`#![deny(warnings)]`, `clippy::pedantic`, `clippy::nursery`, `missing_docs`), paired with our edge-hosted **[Compatibility Portal](https://compat.switchemu.dev)** (`web/compat-portal/`) and the project site at **[switchemu.dev](https://switchemu.dev)** (`web/main-site/`).

---

## Emulator System Architecture: CPU, GPU, and Horizon OS

```mermaid
flowchart TD
    UI["Frontend (ryujinx-rust)<br/>Switch 2 Big Picture UI • iced 0.14 Desktop • winit • CLI"]
    PORTAL["Compatibility Portal (web/compat-portal)<br/>Cloudflare Workers + D1 • compat.switchemu.dev"]
    HLE["HLE Orchestrator (ryujinx-hle)<br/>Loader • Executor • Cheats • GSV Video • GPU Bridge"]
    LIBHAC["Content & Crypto (ryujinx-libhac)<br/>NSP • XCI • NSZ • NUP (S2) • ZBIC • BKTR • AES-XTS/CTR"]
    KERN["Horizon Kernel (ryujinx-kernel)<br/>4-Core Scheduler • KPageTable • SVCs • Sync"]
    HOS["Horizon Services (ryujinx-horizon)<br/>115+ HOS & Switch 2 (Ounce) Services • SurfaceFlinger • Audio/HID/FS/SSL"]
    JIT["CPU JIT (armeilleure + ryujinx-cpu)<br/>AArch64/AArch32 Decoders • IR • Cranelift Tier-0/1 • PPTC"]
    MEM["Memory (ryujinx-memory)<br/>Guest Virtual Address Space • Lock-Free Tracking • Fastmem"]
    GPU["Maxwell & Ampere GPU (ryujinx-graphics-gpu)<br/>GPFIFO • MME/MME2 • Mesh Emulation • BDA • Sparse Textures"]
    SHD["Shader Translator (ryujinx-graphics-shader + spv-generator)<br/>Maxwell & Ampere SM_86 SASS → IR → SPIR-V / GLSL (20,732/20,732 100%)"]
    VK["Vulkan GAL (ryujinx-graphics-vulkan)<br/>ash • GPL Fast-Link • EDS1/2 • Persistent Descriptors • gpu-allocator"]
    GL["OpenGL GAL (ryujinx-graphics-opengl)"]
    AUD["Audio & Input (ryujinx-audio • ryujinx-input)<br/>cpal • libopus • gilrs • DSU/SDL3 • Joy-Con 2 Optical Mouse"]

    UI --> HLE
    UI --> PORTAL
    HLE --> LIBHAC
    HLE --> KERN
    HLE --> HOS
    HLE --> JIT
    HLE --> GPU
    KERN --> MEM
    JIT --> MEM
    GPU --> SHD
    GPU --> VK
    GPU --> GL
    HOS --> AUD
```

---

## Rust Workspace Crate Map

| Layer | Crates / Modules | Responsibilities |
|---|---|---|
| **Application Shell** | `ryujinx` (bin `ryujinx-rust`), `ryujinx-locale-macros` | Switch 2 Big Picture Mode (`src/big_picture.rs`), `iced` 0.14 Desktop GUI, `winit` live window, `--verify-rom` CLI, privacy-sanitized Compat Reporter (`src/compat_report.rs`), 20-locale i18n, Discord RPC, save backup/migration |
| **Compatibility Portal** | `web/compat-portal/` | Cloudflare Workers + D1 TypeScript portal deployed at `https://compat.switchemu.dev` (test results & community report API) |
| **Core & Memory** | `ryujinx-common`, `ryujinx-memory`, `ryujinx-cpu` | Configuration, high-res timers, performance counters, lock-free page tracking, virtual memory & guest fault diagnostics |
| **CPU JIT** | `armeilleure` | Full AArch64 + AArch32/Thumb decoders, SSA IR, Cranelift x86_64/ARM64 Tier-0/Tier-1 codegen, direct tail-call chaining, versioned PPTC cache |
| **Kernel & Horizon OS** | `ryujinx-kernel`, `ryujinx-horizon-common`, `ryujinx-horizon`, `ryujinx-hle`, `ryujinx-*-macros` | Preemptive 4-core scheduler, `KPageTable`, SVCs, CMIF/TIPC IPC server, 115+ HOS & Switch 2 (`switch2`, `gsv`) services, 7 HLE library applets, Atmosphère cheats |
| **Content & Crypto** | `ryujinx-libhac` | Pure-Rust RustCrypto (`aes`, `xts-mode`, `ctr`, `sha2`, `cmac`), NCA/PFS0/HFS0/RomFS/NSP/XCI/NSZ/NUP/ZBIC/BKTR parsers |
| **Maxwell & Ampere GPU / Shaders** | `ryujinx-graphics-gal`, `ryujinx-graphics-gpu`, `ryujinx-graphics-device`, `ryujinx-graphics-shader`, `ryujinx-graphics-texture`, `spv-generator`, `ryujinx-shader-tools` | Batched GAL command stream, GPFIFO/MME/MME2 engine, Maxwell + Ampere (`SM_86`) SASS decoders & optimizers, compute Mesh/Task emulation, `HMMA` lowering, BDA page tables, sparse virtual textures, SPIR-V/GLSL emission, ASTC/BCn/swizzle texture engine |
| **Graphics Backends** | `ryujinx-graphics-vulkan`, `ryujinx-graphics-opengl`, `ryujinx-graphics-renderdoc` | Real Vulkan (`ash`, GPL, EDS1/2, conditional rendering, cross-frame persistent descriptors, `gpu-allocator`), OpenGL (`glutin`), RenderDoc capture integration |
| **Media, Audio & Input** | `ryujinx-graphics-host1x`, `ryujinx-graphics-nvdec`, `ryujinx-graphics-vic`, `ryujinx-graphics-video`, `ryujinx-audio`, `ryujinx-input`, `ryujinx-sdl3-common` | Streaming hardware video decode (`ffmpeg` H.264/VP8/VP9/HEVC), VIC blit/CSC, `cpal` + `libopus` (`hwopus`), `gilrs` P1–P8 gamepads, Joy-Con 2 Optical Mouse |

---

## Maxwell and Ampere Shader Compiler Verification

The standalone `ryujinx-shader-tools` binary compiles Maxwell/Ampere shaders directly to SPIR-V and GLSL for corpus testing and driver debugging:

- **Retail Corpus**: **47,793 retail Switch 1 & Switch 2 shaders** verified (`37,347` Switch 1 + `10,446` Switch 2 Ampere) for SPIR-V/GLSL translation.
- **Workspace Unit Tests**: **3,277 / 3,277 passing (0 failed)** locally on Windows (`--exclude armeilleure`) + full `armeilleure` suite on Linux CI.
- See [docs/ARCHITECTURE.md](https://github.com/RandyNorthrup/ryujinx-rust/blob/main/docs/ARCHITECTURE.md) and [docs/ASSURANCE_CASE.md](https://github.com/RandyNorthrup/ryujinx-rust/blob/main/docs/ASSURANCE_CASE.md) for trust boundaries, threat model, and design invariants.
