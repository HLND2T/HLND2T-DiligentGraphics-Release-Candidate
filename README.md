# HLND2T-DiligentGraphics

HLND2T DiligentGraphics is a GoldSrc-compatiable && SvEngine-compatiable project with DiligentEngine as RHI. The codebase re-implements classic engine workflows with a modern rendering stack and supports multiple graphics backends, including D3D11, D3D12, OpenGL, Vulkan.

[中文README](README.zh-CN.md)

Download: https://github.com/HLND2T/HLND2T-DiligentGraphics-Release-Candidate/releases

## Supported Games

* Half-Life
* Counter-Strike
* Counter-Strike: Condition Zero
* Sven Co-op

## Supported Operating Systems

* Windows
* Linux

## Supported backends:

* D3D12 ( launch parameter: `-d3d12` )

* D3D11 ( launch parameter: `-d3d11` )

* Vulkan ( launch parameter: `-vk` )

* OpenGL ( launch parameter: `-gl` )

## Key Features (vs. Vanilla Half-Life 25th Anniversary)

* **Modern Multi-Backend RHI & Render IPC:** Powered by Diligent Engine (D3D12, D3D11, Vulkan, OpenGL 4.4), supporting out-of-process 64-bit rendering via `-render-ipc` (allowing 32-bit clients on Windows and Linux to use 64-bit Vulkan / D3D11 / D3D12 renderers).
* **Forward+ & Real-Time Path Tracing Pipelines:** Alongside the classic Legacy pipeline (`r_pipeline 0`), supports **Forward+ (`r_pipeline 1`)** and **RTXPT Path Tracing (`r_pipeline 2`)** (`r_pt_mode`: Reference / RealtimeRaw / RealtimeDenoised with NRD denoising) for converted glTF/GLB World Packages.
* **Modern GameAssets Support:** Supports glTF assets as replacements for BSP and MDL, and WEBP, DDS, and PNG images as replacements for legacy WAD and SPR assets.
* **Super Resolution, Ray Reconstruction & HDR Post-Processing:** Built-in **DLSS / DirectSR / FSR 1 (`r_sr`)**, DLAA (`r_sr_quality 0`), **DLSS Ray Reconstruction (`r_rr`)**, manual & GPU auto-exposure (`r_exposure`, `r_exposure_compensation`, `r_autoexposure`), Gaussian Bloom (`r_bloom`), and 6 Tone Mapping curves (`r_tonemap`: Linear, Reinhard, ModifiedReinhard, HejlBurgessDawson, HableUncharted2, ACESFitted).
* **Studio Model Enhancements & First-Person Lower Body:** Supports external textures (`r_studio_external_textures`), cel-shading (`r_studio_celshade`), outlines (`r_studio_outline`), rim lighting (`r_studio_rimlight_*`), anisotropic hair specular/shadow (`r_studio_hair_*`), first-person lower body rendering (`r_drawlowerbody`), lazy/async model loading (`r_studio_lazy_load`, `r_studio_async_load`), fog for transparent objects (`r_fog_trans`), and sprite lerping (`r_sprite_lerping`).
* **Native 64-bit:** Native 64-bit and 32-bit builds for Windows and Linux, including native 64-bit Half-Life, Counter-Strike, Condition Zero, and Sven Co-op game modules.
* **Sven Co-op 5.26 Compatibility:** `-svencoop` / `-game svencoop` SvEngine compatibility mode, supporting official Sven Co-op 5.26 client/server modules, cross-play, and seasonal events.
* **Plugin System & RmlUi Modern HUD:** Loads plugins via `plugins.vdf` using `GoldSrcExt` without brittle gamedata offsets, and ships with the **`RmlUICore`** HTML/CSS modern HUD plugin (powered by RmlUi + FreeType) covering core HUD elements and Sven Co-op modules.
* **SDL3, IME Candidate Window & UTF-8 Improvements:** Upgraded to SDL3 (with `sdl2-compat` for legacy 32-bit mod DLLs), featuring built-in VGUI2 IME composition/candidate panels for CJK input and VGUI2-backed UTF-8 rendering in VGUI1.
* **Asset Integrity Validation & Runtime Upgrades:** Pre-load structural validation for BSP, Studio MDL/IDSQ, and BMP assets (`UtilAssetsIntegrity`) to prevent malformed-asset crashes, `mimalloc` allocator support, `libcurl` HTTP FastDL, and Steamworks 1.65 integration (with `-nosteam` support).
* **SteamNetworkingSockets Transport:** Optional SteamNetworkingSockets transport for Steam-enabled dedicated and listen servers, enabled via the independent `sv_sns_port <port>` port (disabled by default; the server's `<port>` must not be blocked by the firewall for UDP traffic) and automatically falling back to UDP when SNS is unavailable or versions are incompatible; supports reliable/unreliable game channels, separate game and file lanes with BZip2/Zstd compression, and Protobuf game messages. On the client, enable `net_graph 1` or `net_graph 2` to confirm whether the connection is using SNS.
* **Tick/Frame Separation Architecture:** Tick rate is controlled by `sys_tickrate` and frame rate by `fps_max` independently; even when the frame rate far exceeds the tick rate, physics simulation advancement and control feel stay identical to 100 FPS. At high FPS, movement no longer feels sticky and feet no longer get stuck on surf maps.
* **NetChan Asynchronous Compression/Decompression:** bzip2 compression and decompression of game resources run on worker threads, so players downloading files over UDP no longer cause the entire server to freeze.
* **L4D2-like Addonlist & VPK Support:** Mounts VPK v1/v2 archives (single-file and multi-part) via `addonlist.txt` under `<gamedir>/addons` ahead of other search paths, with `-noaddons` to disable; enabled packages follow the L4D2-style addon list.
* **Engine Hardening:** Fixes numerous exploits, memory safety issues, and memory leaks in the vanilla codebase.

## Installation

See [Installation Guide](docs/en/installation.md).

## Compatibility

See [Compatibility](docs/en/compatibility.md).

## Vanilla Bugfixes

See [Vanilla GoldSrc Bug Fixes](docs/en/vanilla-bugfixes.md).

## Screenshots

![](/img/1.png)

![](/img/2.png)
