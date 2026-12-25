# SwitchEmu Graphics Settings & Performance Tuning (Vulkan, OpenGL, 4K)

SwitchEmu is written in Rust and tuned to minimize frame-time jitter, host memory usage, and boot latency without sacrificing hardware accuracy across both **Maxwell (Switch 1)** and **Ampere T239 (Switch 2)** titles. Test reports in the **[compatibility database](https://compat.switchemu.dev/games/tested)** list the graphics card, resolution, and frame rate for each tested game, so you can compare them with your PC. Project overview: **[switchemu.dev](https://switchemu.dev)**.

---

## Vulkan and OpenGL Graphics Backends

### Vulkan (Recommended Default)
Built directly on `ash` + `gpu-allocator` with modern zero-stutter Vulkan extensions automatically detected at startup:
- **`VK_EXT_graphics_pipeline_library` (GPL)**: Splits pipelines into 4 reusable libraries (Vertex Input, Pre-Rasterization, Fragment Shader, Fragment Output) with parallel dual-stage fast-linking and an isolated background LTO worker cache.
- **`VK_EXT_extended_dynamic_state` (EDS1 & EDS2)**: Moves topology, primitive restart, cull mode, front face, depth/stencil test, and rasterizer discard to dynamic command-buffer state—slashing pipeline permutations dramatically.
- **`VK_EXT_conditional_rendering`**: Executes Maxwell/Ampere occlusion-query conditional rendering directly on the GPU with zero mid-frame CPU stalls.
- **`VK_NV_viewport_array2` (`v0.4.0`)**: Automatically probed and enabled on supporting NVIDIA GPUs (`supports_viewport_mask`), eliminating viewport-mask warnings and auto-exposure blowouts in Switch 2 titles like *Mario Tennis Fever*.
- **Hardware-Aware Auto-Performance Tuning (`--auto-tune`, `--auto-target-fps <30|60|120|144>`) (`v0.5.0`)**: Probes host GPU, `DEVICE_LOCAL` VRAM budget, `VK_EXT_graphics_pipeline_library`, and CPU threads at launch (or via one-click **Auto-Tune Now** in Settings / Big Picture) to select safe VRAM eviction, ASTC recompression, and dynamic resolution scaling with hysteresis and CPU-bound backoff. Pair with per-refresh-rate benchmark tables at [compat.switchemu.dev](https://compat.switchemu.dev).
- **5.1× AVX2 ASTC Decoder, 13–18× AVX2 BC7 Encoder & 4 GiB VRAM RT/Texture Pool (`v0.5.0`)**: Bit-exact AVX2 SIMD texture kernels + persistent worker pool, automatic VRAM-pressure ASTC→BC7 recompression (`RYUJINX_NO_AUTO_RECOMPRESS=1` override), safe cold RT eviction with 4-frame active protection, `reclaim_empty_blocks()` slab freeing, `<64 KiB` / readback host buffer routing, `guest_write_journal` BDA sweep skipping + native MME2 `slot=0x3b` HLE (`-58%` *Mario Kart World* compute cost), and non-blocking LTO pipeline cache drain (`save_without_lto()` + `ThreadedRenderer::begin_shutdown()`) eliminating shutdown hangs.
- **True Native 4K (`3840×2160`) & Low-VRAM Discrete GPU Fast Paths (`v0.4.0`–`v0.5.0`)**: End-to-end 4K GSV/HOS display scaling (`--native-4k`), presented-frame `GpuContext::frame_number()` VRAM eviction protecting active RTs and CPU-decoded ASTC textures (`46× → 1×` 4K backbuffer re-uploads), discrete host-cached buffers (`MemoryLocation::GpuToCpu` on small-BAR / `<= 6 GiB` GPUs delivering **`31×` faster `vk_bset`** and **`0 / 17` OOMs** on a 4 GiB GTX 1650), non-contiguous multi-range VB/IB/UBO translation + `1024`-entry physical buffer cache, and deterministic `Arc`-cycle-free GPU teardown.
- **Cross-Frame Persistent Set 1/2/3 Descriptor Sets**: Exact per-handle reference tracking (`persistent_ref_{img_views,buf_views,samplers,buffers}`) retains compiled descriptor sets across frames without spurious wipes on unrelated transient buffer deletes — cutting steady-state descriptor allocations by **115×** (**`0.33` allocs/frame** on *Super Mario Bros. Wonder*), descriptor bind CPU time by **6.9×**, and GPU dispatch overhead by **2.7×**.
- **Zero-Alloc Draw Hot Path & `VK_KHR_push_descriptor`**: Split 4-group `ResolvedBindings` (`ubos`, `ssbos`, `texels`, `vbs+ib`), 64-bucket per-handle mirror generations, lock-free `validated_live_gen` & `dyn_state_gen` fast-skip, batched VB/IB binds, persistently-mapped `StagingRing`, lock-free batched multithreaded GAL streaming (`batch_stream.rs`), and monomorphized `GPFifoProcessor` dispatch.
- **Ampere (`SM_86` / GA10B) Switch 2 Pipeline (`v0.3.0`)**: Full Ampere SASS decoder/translator, compute-emulated Mesh/Task shaders (`ampere_mesh_draw.rs`, `mesh_emulation.rs`), `HMMA` Tensor Core lowering (`hmma_pass.rs`), MME2 macro interpreter, 64-bit BDA GPU page tables, and sparse virtual textures.
- **Persistent Disk Caches**: Both translated SPIR-V shader caches and Vulkan driver `VkPipelineCache` (`vulkan_pso.bin`) persist automatically per Title ID.

### OpenGL & Null Backends
- **OpenGL 4.6 (`--backend opengl`)**: Full GLSL shader translation backend for older GPUs without Vulkan 1.2+.
- **Null (`--backend null`)**: Headless/zero-GPU validation backend for automated CPU/HLE regression testing.

---

## CPU JIT and PPTC Cache (`armeilleure`)

- **Two-Tier Cranelift JIT**:
  - **Tier-0 (Fast Cold Boot)**: Compact instruction units with single-block register promotion compile in microseconds for fast Time-to-First-Frame (TTFF).
  - **Tier-1 (Optimizing Hot Code)**: Hot functions promote asynchronously on background workers with full SSA optimization and Ion register allocation (yielding automatically while cold Tier-0 compiles are active).
- **Direct `CallConv::Tail` Chaining & Lock-Free `FastJitTable`**: Direct O(1) flat atomic dispatch table for 64-bit/32-bit guest code with zero lock contention on hot loops.
- **Zero-Cost Default FPCR Sync**: Fast-paths standard IEEE-754 guest FPCR (`RN`, no FTZ) on x86_64 with zero MXCSR helper calls while preserving bit-exact ARM64/ARM32 rounding/FTZ semantics whenever non-default modes are selected.
- **Per-Image-Version PPTC (`RYUPPTC7`)**: Versioned on-disk caches (`pptc_<image_fp>.bin`) with periodic background checkpointing (every 45s / 8,192 functions), low-priority Linux Tier-1 JIT workers (`PRIO_PROCESS=10`), dirty-skip, merge-on-save, and stale-code/cheat invalidation reload compiled native code across runs in milliseconds.

---

## Recommended SwitchEmu Settings by PC Hardware

| Profile | Backend | Res Scale | Scaling Filter | AA | VRAM Mode | DRAM |
|---|---|---|---|---|---|---|
| **Integrated GPU (Intel Iris Xe / AMD Radeon iGPU)** | Vulkan | `1×` (1080p Docked) | Bilinear or FSR | None / FXAA | `Balanced` | `4 GiB` (or `8 GiB` / `12 GiB` for Switch 2) |
| **Mid-Range Discrete GPU (RTX 3060 / RX 6700 XT)** | Vulkan | `2×` (2160p) | AMD FSR | FXAA / SMAA | `Balanced` | `8 GiB` / `12 GiB` |
| **High-End GPU (RTX 4080+ / RX 7900 XTX)** | Vulkan | `3×`–`4×` | AMD FSR | SMAA + 16× AF | `Conservative` | `12 GiB` |
| **Low-VRAM 4 GiB GPU** | Vulkan | `1×` (720p Handheld) | AMD FSR | None | `Aggressive` + ASTC Recompression | `4 GiB` |

---

## VSync, Frame Pacing, and 120 Hz Modes

- **`Switch` (Recommended for Gameplay)**: Dedicated high-priority `VsyncCompositor` thread using monotonic wall-clock `Instant` timing + Windows high-resolution waitable timers + 2.5 ms final spin margin for sub-0.1 ms pacing jitter at native 30/60 Hz (Switch 1) and up to **`120 Hz` (`8.33 ms`)** on Switch 2.
- **`Unbounded` (Benchmarking / High-Refresh Unlock)**: Presents immediately on every guest `QueueBuffer`, ideal for unlocked-FPS mods and raw throughput benchmarks.
- **`Custom Hz`**: Locks display refresh to any user-chosen rate (`1–1000 Hz`, with quick `120 / 144 / 240 Hz` presets in Desktop & Big Picture Mode), plus live **`F4` Turbo Mode** (`1.25×–4.0×`).
