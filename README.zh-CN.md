# HLND2T-DiligentGraphics

HLND2T DiligentGraphics 是一个以 DiligentEngine 作为 RHI、同时兼容 GoldSrc 与 SvEngine 的项目。该项目使用现代渲染技术栈重新实现了经典引擎工作流，支持 D3D11、D3D12、OpenGL、Vulkan 等多种图形后端。

[英文README](README.md)

下载地址：https://github.com/HLND2T/HLND2T-DiligentGraphics-Release-Candidate/releases

## 支持的游戏

* Half-Life
* Counter-Strike
* Counter-Strike: Condition Zero
* Sven Co-op

## 支持的操作系统

* Windows
* Linux

## 支持的图形后端：

* D3D12 ( 启动参数: `-d3d12` )

* D3D11 ( 启动参数: `-d3d11` )

* Vulkan ( 启动参数: `-vk` )

* OpenGL ( 启动参数: `-gl` )

## 独有特性（对比原版 Half-Life 25 周年版）

* **现代多图形后端与跨进程 Render IPC：** 基于 Diligent Engine 重构渲染层，支持 D3D12、D3D11、Vulkan、OpenGL 4.4，并支持通过 `-render-ipc` 驱动独立 64 位渲染进程（让 Windows/Linux 32 位客户端也能使用 64 位 Vulkan / D3D11 / D3D12 渲染）。
* **Forward+ 与实时路径追踪管线：** 在兼容原版 Legacy 管线（`r_pipeline 0`）的基础上，为转换后的 glTF/GLB 世界包提供 **Forward+（`r_pipeline 1`）** 与 **RTXPT 实时路径追踪（`r_pipeline 2`）**（支持 `r_pt_mode`：Reference / RealtimeRaw / RealtimeDenoised，集成 NRD 降噪）。
* **现代游戏资产支持：** 支持使用 glTF 资产替代 BSP 和 MDL，支持 WEBP、DDS、PNG 图像替代传统 WAD 和 SPR 资产。
* **超分辨率、光线重建与 HDR 后处理：** 内置 **DLSS / DirectSR / FSR 1 超分辨率（`r_sr`）**、DLAA（`r_sr_quality 0`）、**DLSS 光线重建（`r_rr`）**、手动与 GPU 自动曝光（`r_exposure`、`r_exposure_compensation`、`r_autoexposure`）、高斯泛光（`r_bloom`）以及 6 种 Tone Mapping 曲线（`r_tonemap`：Linear、Reinhard、ModifiedReinhard、HejlBurgessDawson、HableUncharted2、ACESFitted）。
* **Studio 模型渲染增强与第一人称下肢：** 支持外部纹理（`r_studio_external_textures`）、卡通渲染 Cel-Shading（`r_studio_celshade`）、描边（`r_studio_outline`）、边缘光（`r_studio_rimlight_*`）、各向异性头发高光与投影（`r_studio_hair_*`）、第一人称下肢渲染（`r_drawlowerbody`）、模型延迟/异步加载（`r_studio_lazy_load`、`r_studio_async_load`）、透明物体雾效（`r_fog_trans`）及 Sprite 插值（`r_sprite_lerping`）。
* **原生 64 位：** 同时提供 Windows 与 Linux 的原生 32 位和 64 位构建，涵盖 Half-Life、Counter-Strike、Condition Zero 及 Sven Co-op 的原生 64 位游戏模块。
* **Sven Co-op 5.26 兼容：** 支持通过 `-svencoop` / `-game svencoop` 切换 SvEngine 兼容模式，可直接加载官方 Sven Co-op 5.26 客户端/服务端模块并与官方服务器互通，完整支持季节活动目录挂载。
* **免 Gamedata 插件系统与 RmlUi 现代 HUD：** 通过 `plugins.vdf` 与 `GoldSrcExt` 接口加载插件（无需脆弱的内存偏移配置），内置基于 RmlUi + FreeType 的 **`RmlUICore`** HTML/CSS 现代 HUD 插件，覆盖常规 HUD 与 Sven Co-op 专属界面模块。
* **SDL3、输入法候选窗与 UTF-8 文本改善：** 底层升级至 SDL3（配合 `sdl2-compat` 兼容旧版 32 位 Mod），支持在 VGUI2 输入框内绘制中文/CJK 输入法组字串与候选词面板，并让 VGUI1 非 ASCII UTF-8 文本自动使用 VGUI2 字体渲染。
* **资产安全校验与底层运行时升级：** 在引擎加载解析前对 BSP、Studio MDL/IDSQ 与 BMP 执行完整性校验（`UtilAssetsIntegrity`）以防止畸形资产引发崩溃；集成 `mimalloc` 内存分配器、`libcurl` HTTP FastDL 与 Steamworks 1.65（支持 `-nosteam` 离线运行）。
* **SteamNetworkingSockets 传输：** 为启用 Steam 的专服与 listen server 提供可选的 SteamNetworkingSockets 传输，通过独立的 `sv_sns_port <port>` 端口启用（默认关闭，服务器的 `<port>` 端口不可被防火墙拦截 UDP 请求），在 SNS 不可用或版本不兼容时自动回退 UDP；支持可靠/非可靠游戏通道、游戏与文件分 Lane 传输（BZip2/Zstd 压缩）以及 Protobuf 游戏消息。可在客户端打开 `net_graph 1` 或 `net_graph 2` 以确认当前连接是否使用了 SNS。
* **Tick/Frame 分离架构：** 使用 `sys_tickrate` 控制 tickrate、使用 `fps_max` 控制 framerate，互不影响；即使帧率远超 tickrate，物理推进与操作手感也能保持与 100 FPS 一致。高 FPS 下移动不再出现粘滞感，在 surf 地图中也不再卡脚。
* **NetChan 异步压缩/解压支持：** 通过 bzip2 压缩、解压游戏资源的任务都在工作线程上完成，不再会有玩家走 UDP 通道下载文件导致整个服务器突然卡顿的情况出现。
* **类 L4D2 Addonlist 与 VPK 支持：** 支持 VPK v1/v2 压缩包（单文件与多分卷）；按 `<gamedir>/addons` 下 `addonlist.txt` 启用的顺序优先挂载，可用 `-noaddons` 关闭，提供类似 L4D2 的插件包列表管理。
* **引擎加固：** 修复了许多原版代码中的 exploit、内存安全问题及内存泄漏。

## 安装指南

请参阅 [安装指南](docs/zh-CN/installation.md)。

## 兼容性

请参阅 [兼容性说明](docs/zh-CN/compatibility.md)。

## 原版 Bug 修复

请参阅 [原版 GoldSrc Bug 修复记录](docs/zh-CN/vanilla-bugfixes.md)。

## 截图

![](/img/1.png)

![](/img/2.png)
