# Architecture & Crates

SwitchEmu (`ryujinx-rust`) is organized as a modular **31-crate Rust workspace** (Rust Edition 2024, MSRV 1.85.0) with strict workspace lints (`#![deny(warnings)]`, `clippy::pedantic`, `clippy::nursery`, `missing_docs`).

---

## High-Level System Architecture

```mermaid
flowchart TD
    UI["Frontend (ryujinx-rust)<br/>iced 0.14 GUI • winit Window • CLI"]
    HLE["HLE Orchestrator (ryujinx-hle)<br/>Loader • Executor • Cheats • GPU Bridge"]
    LIBHAC["Content & Crypto (ryujinx-libhac)<br/>NSP • XCI • NSZ/NCZ • NRO • BKTR • AES-XTS/CTR"]
    KERN["Horizon Kernel (ryujinx-kernel)<br/>4-Core Scheduler • KPageTable • SVCs • Sync"]
    HOS["Horizon Services (ryujinx-horizon)<br/>115 HOS Services • SurfaceFlinger • Audio/HID/FS/BSD/SSL"]
    JIT["CPU JIT (armeilleure + ryujinx-cpu)<br/>AArch64/AArch32 Decoders • IR • Cranelift Tier-0/1 • PPTC"]
    MEM["Memory (ryujinx-memory)<br/>Guest Virtual Address Space • Fastmem"]
    GPU["Maxwell GPU (ryujinx-graphics-gpu)<br/>GPFIFO • 3D/2D/Compute/DMA • Texture/Buffer Cache"]
    SHD["Shader Translator (ryujinx-graphics-shader + spv-generator)<br/>Maxwell SASS → IR → SPIR-V / GLSL (20,732/20,732 100%)"]
    VK["Vulkan GAL (ryujinx-graphics-vulkan)<br/>ash • GPL Fast-Link • EDS1/2 • gpu-allocator"]
    GL["OpenGL GAL (ryujinx-graphics-opengl)"]
    AUD["Audio & Input (ryujinx-audio • ryujinx-input)<br/>cpal • libopus • gilrs • DSU/SDL3"]

    UI --> HLE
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

## Workspace Crate Map

| Layer | Crates | Responsibilities |
|---|---|---|
| **Application Shell** | `ryujinx` (bin `ryujinx-rust`), `ryujinx-locale-macros` | `iced` 0.14 desktop GUI, `winit` live window, CLI runner, 20-locale i18n, Discord RPC, save backup/migration |
| **Core & Memory** | `ryujinx-common`, `ryujinx-memory`, `ryujinx-cpu` | Configuration, high-res timers, performance counters, virtual memory & guest fault diagnostics |
| **CPU JIT** | `armeilleure` | Full AArch64 + AArch32/Thumb decoders, SSA IR, Cranelift x86_64/ARM64 Tier-0/Tier-1 codegen, native PPTC cache |
| **Kernel & Horizon OS** | `ryujinx-kernel`, `ryujinx-horizon-common`, `ryujinx-horizon`, `ryujinx-hle`, `ryujinx-*-macros` | Preemptive 4-core scheduler, `KPageTable`, SVCs, CMIF/TIPC IPC server, 115 HOS services, 7 HLE library applets, Atmosphere cheats |
| **Content & Crypto** | `ryujinx-libhac` | Pure-Rust RustCrypto (`aes`, `xts-mode`, `ctr`, `sha2`, `cmac`), NCA/PFS0/HFS0/RomFS/NSP/XCI/NSZ/BKTR parsers |
| **Maxwell GPU & Shaders** | `ryujinx-graphics-gal`, `ryujinx-graphics-gpu`, `ryujinx-graphics-device`, `ryujinx-graphics-shader`, `ryujinx-graphics-texture`, `spv-generator`, `ryujinx-shader-tools` | GPFIFO/MME command engine, Maxwell SASS decoder & optimizer, SPIR-V/GLSL emission, ASTC/BCn/swizzle texture engine |
| **Graphics Backends** | `ryujinx-graphics-vulkan`, `ryujinx-graphics-opengl`, `ryujinx-graphics-renderdoc` | Real Vulkan (`ash`, GPL, EDS1/2, `gpu-allocator`), OpenGL (`glutin`), RenderDoc capture integration |
| **Media, Audio & Input** | `ryujinx-graphics-host1x`, `ryujinx-graphics-nvdec`, `ryujinx-graphics-vic`, `ryujinx-graphics-video`, `ryujinx-audio`, `ryujinx-input`, `ryujinx-sdl3-common` | Hardware video decode (`ffmpeg` H.264/VP8/VP9), VIC blit/CSC, `cpal` + `libopus` (`hwopus`), `gilrs` P1–P8 gamepads |

---

## Shader Compiler Verification

The standalone `ryujinx-shader-tools` binary compiles Maxwell shaders directly to SPIR-V and GLSL for corpus testing and driver debugging:

- **Retail Corpus**: **20,732 / 20,732 shaders across 67 retail Switch titles (100.00% pass rate)** for both SPIR-V and GLSL output.
- See [docs/ARCHITECTURE.md](https://github.com/RandyNorthrup/ryujinx-rust/blob/main/docs/ARCHITECTURE.md) and [docs/ASSURANCE_CASE.md](https://github.com/RandyNorthrup/ryujinx-rust/blob/main/docs/ASSURANCE_CASE.md) for trust boundaries, threat model, and design invariants.
