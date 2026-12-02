# Compatibility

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
| 64-bit HLND2T engine module loading | 64-bit engine loading `client` / `server` | ⚠️ Self-built only | Can only load 64-bit `client` / `server` binaries built by HLND2T |
| Multiplayer (Vanilla Client → HLND2T Server) | Vanilla Steam GoldSrc 10210 client → HLND2T server | ✅ OK | Supported on both 32-bit and 64-bit servers |
| Multiplayer (Vanilla Client → HLND2T Server) | Vanilla Steam GoldSrc 8684 client → HLND2T server | ✅ OK | Supported on both 32-bit and 64-bit servers |
| Multiplayer (Vanilla Client → HLND2T Server) | Vanilla Steam Sven Co-op 5.26 client → HLND2T server | ✅ OK | Supported on both 32-bit and 64-bit servers |
| Multiplayer (Vanilla Client → HLND2T Server) | Legacy P47 protocol GoldSrc client → HLND2T server | ❌ Unsupported | Not supported on either 32-bit or 64-bit servers |
| Multiplayer (HLND2T Client → Vanilla Server) | HLND2T client → Vanilla Steam GoldSrc 10210 server | ✅ OK | Supported on both 32-bit and 64-bit clients |
| Multiplayer (HLND2T Client → Vanilla Server) | HLND2T client → Vanilla Steam GoldSrc 8684 server | ✅ OK | Supported on both 32-bit and 64-bit clients |
| Multiplayer (HLND2T Client → Vanilla Server) | HLND2T client → Vanilla Steam Sven Co-op 5.26 server | ✅ OK | Supported on both 32-bit and 64-bit clients |
| Multiplayer (HLND2T Client → Vanilla Server) | HLND2T client → Legacy P47 protocol GoldSrc server | ❌ Unsupported | Not supported on either 32-bit or 64-bit clients |
| MetaHookSv Compatibility | 32-bit HLND2T client | ⚠️ Theoretical | Supported in theory, but gamedata is not provided |
| MetaHookSv Compatibility | 64-bit HLND2T client | ❌ Unsupported | MetaHookSv does not have 64-bit support |
