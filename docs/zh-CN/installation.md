# 安装指南

## 1. 下载

从 [GitHub Releases](https://github.com/HLND2T/HLND2T-DiligentGraphics-Release-Candidate/releases) 下载最新版本。

## 2. 安装游戏文件

选择以下任意一种方式：

- **使用已有 Steam 游戏目录：** 解压并将从 Releases 下载的所有文件直接复制到游戏目录中，覆盖已有文件。例如：
  - `X:\SteamLibrary\steamapps\common\Sven Co-op`
  - `X:\SteamLibrary\steamapps\common\Half-Life`
- **手动下载完整游戏资源：** 先使用 `steamcmd` 或 `DepotDownloader` 下载完整的游戏资源，再将从 Releases 下载的所有文件复制到该目录中并覆盖已有文件。

## 3. 为专用服务器补上 steamclient

只运行游戏客户端的话，可以跳过本节。

专用服务器（`hlds` / `svends`）启动时如果报 `Unable to initialize Steam`，表示服务器目录里缺少 steamclient 文件。release 无法附带这些文件，需要你自己补一份。以下三种方式任选一种；ARM64 服务器请直接看方式二。

### 方式一：从已安装的 Steam 复制（推荐）

1. 打开 Steam 的安装文件夹（默认 `C:\Program Files (x86)\Steam`）。
2. 按服务器位数，把下列文件复制到 `hlds.exe` / `svends.exe` 所在的目录：

   | 服务器 | 需要的文件 |
   | --- | --- |
   | 64 位 | `steamclient64.dll`、`tier0_s64.dll`、`vstdlib_s64.dll`、`steamwebrtc64.dll` |
   | 32 位 | `steamclient.dll`、`tier0_s.dll`、`vstdlib_s.dll`、`steamwebrtc.dll` |

3. 重新启动服务器，控制台出现 `Connection to Steam servers successful.` 即表示成功。

> 32 位服务器通常已经自带这些文件，只有确实缺失时才需要复制。

### 方式二：使用 TinySteamClient

[TinySteamClient](https://github.com/DrAbcOfficial/TinySteamClient) 是专为 GoldSrc 专用服务器准备的替代品，不需要安装或登录 Steam。从它的 Releases 页面下载，把其中的 `steamclient64.dll`（32 位为 `steamclient.dll`，Linux / macOS 为 `steamclient.so` / `steamclient.dylib`）放进服务器目录即可。

它只影响专用服务器，在同一台机器上用 Steam 客户端玩游戏不会受影响。

ARM64 服务器使用本方法。

### 方式三：用 SteamCMD 下载

如果这台机器本来就用 SteamCMD 管理服务器，可以下载 AppID `1007`（Steamworks SDK Redist），再把其中的同名文件复制到服务器目录。以后需要更新时重复一次即可。

### Linux 服务器

Linux 上不使用上面的 `.dll`，而是把 steamclient 放到固定的位置：

```bash
mkdir -p ~/.steam/sdk64
cp <steamclient.so 的所在位置> ~/.steam/sdk64/steamclient.so
```

32 位服务器把上面的 `sdk64` 换成 `sdk32`。如果机器上装过 Steam，这个位置通常已经有文件，先确认缺失再复制。

TinySteamClient 的 `steamclient.so` 同样放进这个位置即可，不需要另外的安装步骤。

### 方式三：免 Steam 启动

启动参数加上 `-nosteam`，服务器就不会加载 steamclient。

* 你将无法加入正版验证的服务器

## 4. 启动

### Windows

- **游戏客户端：** 运行 `hl.exe`（Half-Life）或 `svencoop.exe`（Sven Co-op）。
- **Dedicated Server：** 运行 `hlds.exe`（Half-Life）或 `svends.exe`（Sven Co-op）。

### Linux

- **游戏客户端：** 运行 `hl`（Half-Life）或 `svencoop`（Sven Co-op）。
- **Dedicated Server：** 运行 `hlds`（Half-Life）或 `svends`（Sven Co-op）。
