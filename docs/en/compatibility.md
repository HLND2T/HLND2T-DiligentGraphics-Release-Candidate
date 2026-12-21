# Compatibility

## Game, Mod, and Multiplayer Compatibility

| Category | Item / Scenario | Compatibility | Notes |
| ---- | ---- | ---- | ---- |
| 32-bit HLND2T engine loading vanilla Steam 10210 client (`client.dll` / `client.so`) | Half-Life | ✅ OK | — |
| 32-bit HLND2T engine loading vanilla Steam 10210 client (`client.dll` / `client.so`) | Counter-Strike | ✅ OK | — |
| 32-bit HLND2T engine loading vanilla Steam 10210 client (`client.dll` / `client.so`) | Day of Defeat | ✅ OK | — |
| 32-bit HLND2T engine loading vanilla Steam 10210 client (`client.dll` / `client.so`) | Sven Co-op | ✅ OK | — |
| 32-bit HLND2T engine loading vanilla Steam 10210 client (`client.dll` / `client.so`) | Counter-Strike: Condition Zero | ⚠️ Untested | Should work in theory, but untested |
| 32-bit HLND2T engine loading vanilla Steam 10210 client (`client.dll` / `client.so`) | Counter-Strike: Condition Zero Deleted Scene | ⚠️ Untested | Should work in theory, but untested |
| 32-bit HLND2T engine loading vanilla Steam 10210 client (`client.dll` / `client.so`) | Opposing Force | ⚠️ Untested | Should work in theory, but untested |
| 32-bit HLND2T engine loading vanilla Steam 10210 client (`client.dll` / `client.so`) | Blue Shift | ⚠️ Untested | Should work in theory, but untested |
| 32-bit HLND2T engine loading vanilla Steam 10210 client (`client.dll` / `client.so`) | Other mods | ❓ Unknown / ❌ Unsupported | Compatibility unknown; mods with custom modified renderers such as Cry of Fear definitely do not work |
| 32-bit HLND2T engine loading vanilla Steam 10210 server (`server.dll` / `server.so`) | Half-Life | ✅ OK | — |
| 32-bit HLND2T engine loading vanilla Steam 10210 server (`server.dll` / `server.so`) | Counter-Strike | ✅ OK | — |
| 32-bit HLND2T engine loading vanilla Steam 10210 server (`server.dll` / `server.so`) | Day of Defeat | ✅ OK | — |
| 32-bit HLND2T engine loading vanilla Steam 10210 server (`server.dll` / `server.so`) | Sven Co-op | ✅ OK | — |
| 32-bit HLND2T engine loading vanilla Steam 10210 server (`server.dll` / `server.so`) | Other mods | ❓ Unknown | Compatibility unknown, though all should work in theory |
| Multiplayer (Vanilla Client → HLND2T Server) | Vanilla Steam GoldSrc 10210 client → HLND2T server | ✅ OK | Supported on both 32-bit and 64-bit servers |
| Multiplayer (Vanilla Client → HLND2T Server) | Vanilla Steam GoldSrc 8684 client → HLND2T server | ✅ OK | Supported on both 32-bit and 64-bit servers |
| Multiplayer (Vanilla Client → HLND2T Server) | Vanilla Steam Sven Co-op 5.26 client → HLND2T server | ✅ OK | Supported on both 32-bit and 64-bit servers |
| Multiplayer (Vanilla Client → HLND2T Server) | Legacy P47 protocol GoldSrc client → HLND2T server | ❌ Unsupported | Not supported on either 32-bit or 64-bit servers |
| Multiplayer (HLND2T Client → Vanilla Server) | HLND2T client → Vanilla Steam GoldSrc 10210 server | ✅ OK | Supported on both 32-bit and 64-bit clients |
| Multiplayer (HLND2T Client → Vanilla Server) | HLND2T client → Vanilla Steam GoldSrc 8684 server | ✅ OK | Supported on both 32-bit and 64-bit clients |
| Multiplayer (HLND2T Client → Vanilla Server) | HLND2T client → Vanilla Steam Sven Co-op 5.26 server | ✅ OK | Supported on both 32-bit and 64-bit clients |
| Multiplayer (HLND2T Client → Vanilla Server) | HLND2T client → Legacy P47 protocol GoldSrc server | ❌ Unsupported | Not supported on either 32-bit and 64-bit clients |
| Multiplayer (HLND2T Client → ReHLDS Server) | HLND2T client → ReHLDS server | ✅ OK | — |
| MetaHookSv Compatibility | 32-bit HLND2T client | ⚠️ Theoretical | Supported in theory, but gamedata is not provided |
| MetaHookSv Compatibility | 64-bit HLND2T client | ❌ Unsupported | MetaHookSv does not have 64-bit support |

## Server Plugin Compatibility

| Plugin | 32-bit HLND2T Server | 64-bit HLND2T Server | Notes |
| ---- | ---- | ---- | ---- |
| `metamod-p` | ⚠️ Limited (Untested) | ❌ Unsupported | Limited support on 32-bit servers (untested); unsupported on 64-bit |
| `metamod-r` | ❌ Unsupported | ❌ Unsupported | — |
| `AMX Mod X (amxx)` | ❌ Unsupported | ❌ Unsupported | — |
| `metamod-svencoop` | ✅ Official Support | ✅ Official Support | Officially supported on both 32-bit and 64-bit servers |

## Rendering Backend Compatibility Matrix (Inplace / IPC / Windows / Linux)

- **Inplace (default):** The render backend runs inside the main game process. Windows (32-bit and 64-bit) and Linux 64-bit use Inplace mode by default; Linux 32-bit builds omit the Diligent backend due to the lack of 32-bit Linux DXC and cannot run Diligent graphics APIs in Inplace mode.
- **IPC (`-render-ipc`):** The game client drives a separate 64-bit `GoldSrcRenderServer` process over IPC, supporting windowed mode and borderless desktop fullscreen (exclusive fullscreen is unsupported).

| Rendering Backend / Launch Option | Windows Inplace | Windows IPC (`-render-ipc`) | Linux x64 Inplace | Linux x86 Inplace | Linux IPC (`-render-ipc`) | Notes |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| D3D12 (`-d3d12`) | ✅ OK (default) | ✅ OK | ❌ Unsupported | ❌ Unsupported | ❌ Unsupported | Windows only; supported on both 32-bit and 64-bit clients |
| D3D11 (`-d3d11`) | ✅ OK | ✅ OK | ❌ Unsupported | ❌ Unsupported | ❌ Unsupported | Windows only; supported on both 32-bit and 64-bit clients |
| Vulkan (`-vk`) | ✅ OK | ✅ OK | ✅ OK (default) | ❌ Unsupported | ✅ OK | Linux 64-bit Inplace supports X11 and Wayland; Linux 32-bit must use `-render-ipc -vk`; Linux IPC supports X11 only (no Wayland) |
| OpenGL (`-gl`) | ✅ OK | ❌ Unsupported | ✅ OK | ❌ Unsupported | ❌ Unsupported | Inplace only (presents via GLX/X11 on Linux); rejected during IPC server handshake |
| WebGPU (`-webgpu`) | ⚠️ Experimental | ❌ Unsupported | ❌ Unsupported | ❌ Unsupported | ❌ Unsupported | Built on Windows Inplace with basic shader validation only; not covered by full gameplay or image regression testing; unsupported on Linux and IPC |
| Dummy (`--graphics-backend dummy`) | ✅ OK | ❌ Unsupported | ✅ OK | ✅ OK | ❌ Unsupported | Null backend that renders nothing and ignores graphics API options; IPC Dummy is only for windowless protocol tests |

## Rendering Pipeline Compatibility Matrix

| Render Pipeline | D3D11 | D3D12 | Vulkan | OpenGL | Notes |
| ---- | ---- | ---- | ---- | ---- | ---- |
| `r_pipeline 0` (Legacy) | ✅ OK | ✅ OK | ✅ OK | ✅ OK | — |
| `r_pipeline 1` (Forward+) | ✅ OK | ✅ OK | ✅ OK | ✅ OK | — |
| `r_pipeline 2` (RTXPT Path Tracing) | ❌ Unsupported | ✅ OK | ✅ OK | ❌ Unsupported | Only D3D12 and Vulkan are supported |
