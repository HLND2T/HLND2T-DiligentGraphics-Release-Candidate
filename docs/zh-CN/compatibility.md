# 兼容性说明

## 游戏、Mod 与联机兼容性

| 类别 | 项目 / 场景 | 兼容性 | 说明 |
| ---- | ---- | ---- | ---- |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 客户端 (`client.dll` / `client.so`) | Half-Life | ✅ OK | — |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 客户端 (`client.dll` / `client.so`) | Counter-Strike | ✅ OK | — |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 客户端 (`client.dll` / `client.so`) | Day of Defeat | ✅ OK | — |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 客户端 (`client.dll` / `client.so`) | Sven Co-op | ✅ OK | — |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 客户端 (`client.dll` / `client.so`) | Counter-Strike: Condition Zero | ⚠️ 未测试 | 理论上无问题，但是未测试 |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 客户端 (`client.dll` / `client.so`) | Counter-Strike: Condition Zero Deleted Scene | ⚠️ 未测试 | 理论上无问题，但是未测试 |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 客户端 (`client.dll` / `client.so`) | Opposing Force | ⚠️ 未测试 | 理论上无问题，但是未测试 |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 客户端 (`client.dll` / `client.so`) | Blue Shift | ⚠️ 未测试 | 理论上无问题，但是未测试 |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 客户端 (`client.dll` / `client.so`) | 其他 Mod | ❓ 未知 / ❌ 不支持 | 兼容性未知；像 Cry of Fear 这种自行修改了渲染器的 Mod 肯定不行 |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 服务端 (`server.dll` / `server.so`) | Half-Life | ✅ OK | — |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 服务端 (`server.dll` / `server.so`) | Counter-Strike | ✅ OK | — |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 服务端 (`server.dll` / `server.so`) | Day of Defeat | ✅ OK | — |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 服务端 (`server.dll` / `server.so`) | Sven Co-op | ✅ OK | — |
| 32 位 HLND2T 引擎加载 Steam 原版 10210 服务端 (`server.dll` / `server.so`) | 其他 Mod | ❓ 未知 | 兼容性未知，但是理论上应该都支持 |
| 联机互通（原版客户端 → HLND2T 服务端） | Steam 原版 GoldSrc 10210 客户端 → HLND2T 服务端 | ✅ OK | 无论 32 位还是 64 位服务端均支持 |
| 联机互通（原版客户端 → HLND2T 服务端） | Steam 原版 GoldSrc 8684 客户端 → HLND2T 服务端 | ✅ OK | 无论 32 位还是 64 位服务端均支持 |
| 联机互通（原版客户端 → HLND2T 服务端） | Steam 原版 Sven Co-op 5.26 客户端 → HLND2T 服务端 | ✅ OK | 无论 32 位还是 64 位服务端均支持 |
| 联机互通（原版客户端 → HLND2T 服务端） | 旧版 P47 协议 GoldSrc 客户端 → HLND2T 服务端 | ❌ 不支持 | 无论 32 位还是 64 位服务端均不支持 |
| 联机互通（HLND2T 客户端 → 原版服务端） | HLND2T 客户端 → Steam 原版 GoldSrc 10210 服务端 | ✅ OK | 无论 32 位还是 64 位客户端均支持 |
| 联机互通（HLND2T 客户端 → 原版服务端） | HLND2T 客户端 → Steam 原版 GoldSrc 8684 服务端 | ✅ OK | 无论 32 位还是 64 位客户端均支持 |
| 联机互通（HLND2T 客户端 → 原版服务端） | HLND2T 客户端 → Steam 原版 Sven Co-op 5.26 服务端 | ✅ OK | 无论 32 位还是 64 位客户端均支持 |
| 联机互通（HLND2T 客户端 → 原版服务端） | HLND2T 客户端 → 旧版 P47 协议 GoldSrc 服务端 | ❌ 不支持 | 无论 32 位还是 64 位客户端均不支持 |
| 联机互通（HLND2T 客户端 → ReHLDS 服务端） | HLND2T 客户端 → ReHLDS 服务端 | ✅ OK | — |
| MetaHookSv 兼容性 | 32 位 HLND2T 客户端 | ⚠️ 理论支持 | 理论上支持，但是不提供 gamedata |
| MetaHookSv 兼容性 | 64 位 HLND2T 客户端 | ❌ 不支持 | MetaHookSv 没有 64 位支持 |

## 服务端插件兼容性

| 插件 | 32 位 HLND2T 服务端 | 64 位 HLND2T 服务端 | 说明 |
| ---- | ---- | ---- | ---- |
| `metamod-p` | ⚠️ 有限支持（未测试） | ❌ 不支持 | 32 位服务端有限支持（未测试）；64 位不支持 |
| `metamod-r` | ❌ 不支持 | ❌ 不支持 | — |
| AMX Mod X (`amxx`) | ❌ 不支持 | ❌ 不支持 | — |
| `metamod-svencoop` | ✅ 官方支持 | ✅ 官方支持 | 32 位与 64 位服务端均官方支持 |

## 渲染后端兼容性矩阵（Inplace / IPC / Windows / Linux）

- **Inplace（默认）**：渲染后端在游戏主进程内运行。Windows（32 位与 64 位）以及 Linux 64 位默认使用 Inplace 模式；Linux 32 位构建因缺少 32 位 DXC 不包含 Diligent 后端，无法以 Inplace 模式使用图形后端。
- **IPC（`-render-ipc`）**：游戏进程作为客户端通过跨进程通信驱动独立的 64 位 `GoldSrcRenderServer` 渲染，支持窗口化与无边框桌面全屏（不支持独占全屏）。

| 渲染后端 / 启动参数 | Windows Inplace | Windows IPC (`-render-ipc`) | Linux x64 Inplace | Linux x86 Inplace | Linux IPC (`-render-ipc`) | 说明 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| D3D12 (`-d3d12`) | ✅ OK（默认） | ✅ OK | ❌ 不支持 | ❌ 不支持 | ❌ 不支持 | 仅支持 Windows；32 位与 64 位客户端均可使用 |
| D3D11 (`-d3d11`) | ✅ OK | ✅ OK | ❌ 不支持 | ❌ 不支持 | ❌ 不支持 | 仅支持 Windows；32 位与 64 位客户端均可使用 |
| Vulkan (`-vk`) | ✅ OK | ✅ OK | ✅ OK（默认） | ❌ 不支持 | ✅ OK | Linux 64 位 Inplace 支持 X11 与 Wayland；Linux 32 位必须配合 `-render-ipc -vk` 使用；Linux IPC 仅支持 X11（不支持 Wayland） |
| OpenGL (`-gl`) | ✅ OK | ❌ 不支持 | ✅ OK | ❌ 不支持 | ❌ 不支持 | 仅支持 Inplace（Linux 通过 GLX/X11 呈现）；IPC 服务端握手直接拒绝 OpenGL |
| WebGPU (`-webgpu`) | ⚠️ 实验性保留 | ❌ 不支持 | ❌ 不支持 | ❌ 不支持 | ❌ 不支持 | 仅 Windows Inplace 保留构建与基础着色器测试，未做完整游戏运行与图像回归验证；Linux 与 IPC 均不支持 |
| Dummy (`--graphics-backend dummy`) | ✅ OK | ❌ 不支持 | ✅ OK | ✅ OK | ❌ 不支持 | 空渲染后端，不渲染画面并忽略图形 API 参数；IPC 仅用于无窗口协议测试 |

## 渲染管线兼容性矩阵

| 渲染管线 | D3D11 | D3D12 | Vulkan | OpenGL | 说明 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| `r_pipeline 0` (Legacy) | ✅ OK | ✅ OK | ✅ OK | ✅ OK | — |
| `r_pipeline 1` (Forward+) | ✅ OK | ✅ OK | ✅ OK | ✅ OK | — |
| `r_pipeline 2` (RTXPT 路径追踪) | ❌ 不支持 | ✅ OK | ✅ OK | ❌ 不支持 | 仅支持 D3D12 与 Vulkan |
