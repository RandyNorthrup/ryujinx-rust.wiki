# Graphics & Performance Tuning

SwitchEmu is engineered from the ground up in Rust to minimize frame-time jitter, host memory usage, and boot latency without sacrificing hardware accuracy.

---

## Graphics Backends

### Vulkan (Recommended Default)
Built directly on `ash` + `gpu-allocator` with modern zero-stutter Vulkan extensions automatically detected at startup:
- **`VK_EXT_graphics_pipeline_library` (GPL)**: Splits pipelines into 4 reusable libraries (Vertex Input, Pre-Rasterization, Fragment Shader, Fragment Output) with parallel dual-stage fast-linking and an isolated background LTO worker cache.
- **`VK_EXT_extended_dynamic_state` (EDS1 & EDS2)**: Moves topology, primitive restart, cull mode, front face, depth/stencil test, and rasterizer discard to dynamic command-buffer state—slashing pipeline permutations dramatically.
- **`VK_EXT_conditional_rendering`**: Executes Maxwell occlusion-query conditional rendering directly on the GPU with zero mid-frame CPU stalls.
- **Zero-Alloc Draw Hot Path & `VK_KHR_push_descriptor`**: Per-submission `ResolvedBindings` UBO/SSBO/VB/IB cache with 64-bucket per-handle mirror generations, lock-free `validated_live_gen` & `dyn_state_gen` fast-skip, batched VB/IB binds, persistently-mapped `StagingRing`, and monomorphized `GPFifoProcessor` dispatch.
- **Pre-Acquire Command Submission Overlap**: Offscreen 3D render passes flush to the GPU *before* `vkAcquireNextImageKHR`, overlapping 3D rasterization with presentation swapchain acquisition.
- **Persistent Disk Caches**: Both translated SPIR-V shader caches and Vulkan driver `VkPipelineCache` (`vulkan_pso.bin`) persist automatically per Title ID.

### OpenGL & Null Backends
- **OpenGL 4.6 (`--backend opengl`)**: Full GLSL shader translation backend for older GPUs without Vulkan 1.2+.
- **Null (`--backend null`)**: Headless/zero-GPU validation backend for automated CPU/HLE regression testing.

---

## CPU JIT & PPTC (`armeilleure`)

- **Two-Tier Cranelift JIT**:
  - **Tier-0 (Fast Cold Boot)**: Compact 64-instruction units with single-block register promotion compile in microseconds for fast Time-to-First-Frame (TTFF).
  - **Tier-1 (Optimizing Hot Code)**: Functions crossing the 512-hit threshold promote asynchronously on background workers with full SSA optimization and Ion register allocation (yielding automatically while cold Tier-0 compiles are active).
- **Lock-Free `FastJitTable`**: Direct O(1) flat atomic dispatch table for 64-bit guest code (zero lock contention on hot loops).
- **Zero-Cost Default FPCR Sync**: Fast-paths standard IEEE-754 guest FPCR (`RN`, no FTZ) on x86_64 with zero MXCSR helper calls or register spills while preserving bit-exact ARM64 rounding/FTZ semantics whenever guest `MSR FPCR` selects non-default modes.
- **Persistent Translated Code Cache (PPTC)**: ASLR-independent host-relative calls allow compiled native code (`pptc.bin`) to reload directly across runs in tens of milliseconds.

---

## Recommended Settings by Hardware Tier

| Profile | Backend | Res Scale | Scaling Filter | AA | VRAM Mode | DRAM |
|---|---|---|---|---|---|---|
| **Integrated GPU (Intel Iris Xe / AMD Radeon iGPU)** | Vulkan | `1×` (1080p Docked) | Bilinear or FSR | None / FXAA | `Balanced` | `4 GiB` (or `8 GiB` for heavy titles) |
| **Mid-Range Discrete GPU (RTX 3060 / RX 6700 XT)** | Vulkan | `2×` (2160p) | AMD FSR | FXAA / SMAA | `Balanced` | `8 GiB` |
| **High-End GPU (RTX 4080+ / RX 7900 XTX)** | Vulkan | `3×`–`4×` | AMD FSR | SMAA + 16× AF | `Conservative` | `8 GiB` |
| **Low-VRAM 4 GiB GPU** | Vulkan | `1×` (720p Handheld) | AMD FSR | None | `Aggressive` + ASTC Recompression | `4 GiB` |

---

## VSync & Frame Pacing Modes

- **`Switch` (Recommended for Gameplay)**: Dedicated high-priority `VsyncCompositor` thread using monotonic wall-clock `Instant` timing + Windows high-resolution waitable timers + 2.5 ms final spin margin for sub-0.1 ms pacing jitter at native 30 Hz (`swap_interval = 2`) and 60 Hz (`swap_interval = 1`).
- **`Unbounded` (Benchmarking / High-Refresh Unlock)**: Presents immediately on every guest `QueueBuffer`, ideal for unlocked-FPS mods and raw throughput benchmarks.
- **`Custom Hz`**: Locks display refresh to any user-chosen rate (`1–1000 Hz`), plus live **`F4` Turbo Mode** (`1.25×–4.0×`).
