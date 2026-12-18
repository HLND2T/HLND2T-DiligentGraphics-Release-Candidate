# Installation

## 1. Download

Download the latest release from [GitHub Releases](https://github.com/HLND2T/HLND2T-DiligentGraphics-Release-Candidate/releases).

## 2. Install Game Files

Choose one of the following methods:

- **Use an existing Steam installation:** Extract and copy all files from the downloaded release directly into your game directory, overwriting existing files. For example:
  - `X:\SteamLibrary\steamapps\common\Sven Co-op`
  - `X:\SteamLibrary\steamapps\common\Half-Life`
- **Download game assets manually:** Use `steamcmd` or `DepotDownloader` to download the complete game assets first, then copy all files from the downloaded release into that directory and overwrite existing files.

## 3. Add steamclient for a Dedicated Server

Skip this section if you only run the game client.

If a dedicated server (`hlds` / `svends`) fails to start with `Unable to initialize Steam`, the steamclient files are missing from the server directory. Releases cannot bundle them, so you need to supply them yourself. Choose one of the three options below; on ARM64 servers go straight to Option 2.

### Option 1: Copy from your installed Steam (recommended)

1. Open your Steam installation folder (by default `C:\Program Files (x86)\Steam`).
2. Copy the files below into the folder that contains `hlds.exe` / `svends.exe`, matching your server's bitness:

   | Server | Files needed |
   | --- | --- |
   | 64-bit | `steamclient64.dll`, `tier0_s64.dll`, `vstdlib_s64.dll`, `steamwebrtc64.dll` |
   | 32-bit | `steamclient.dll`, `tier0_s.dll`, `vstdlib_s.dll`, `steamwebrtc.dll` |

3. Start the server again. `Connection to Steam servers successful.` in the console means it worked.

> 32-bit servers usually already include these files; copy them only if they are actually missing.

### Option 2: Use TinySteamClient

[TinySteamClient](https://github.com/DrAbcOfficial/TinySteamClient) is a replacement written specifically for GoldSrc dedicated servers and needs no Steam installation or login. Download it from its Releases page and put `steamclient64.dll` (32-bit: `steamclient.dll`; Linux/macOS: `steamclient.so` / `steamclient.dylib`) into the server folder.

It only affects dedicated servers; playing with the Steam client on the same machine is unaffected.

ARM64 servers use this option.

### Option 3: Download with SteamCMD

If the machine already manages servers with SteamCMD, download AppID `1007` (Steamworks SDK Redist) and copy the same files into the server folder. Repeat the step whenever you want to update.

### Linux Servers

Linux does not use the `.dll` files above; steamclient goes to a fixed location instead:

```bash
mkdir -p ~/.steam/sdk64
cp <where steamclient.so is> ~/.steam/sdk64/steamclient.so
```

For a 32-bit server use `sdk32` instead of `sdk64`. If Steam is installed on the machine, this location usually already has the file — check before copying.

TinySteamClient's `steamclient.so` goes to the same location; no extra installation step is needed.

### Option 3: No Steam

Add `-nosteam` to the launch parameters and the server will not load steamclient.

* You will not be able to join server with Steam verification enabled.

## 4. Launch

### Windows

- **Game Client:** Launch `hl.exe` (Half-Life) or `svencoop.exe` (Sven Co-op).
- **Dedicated Server:** Launch `hlds.exe` (Half-Life) or `svends.exe` (Sven Co-op).

### Linux

- **Game Client:** Launch `hl` (Half-Life) or `svencoop` (Sven Co-op).
- **Dedicated Server:** Launch `hlds` (Half-Life) or `svends` (Sven Co-op).
