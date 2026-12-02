# 兼容性说明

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
| 64 位 HLND2T 引擎模块加载 | 64 位引擎加载 `client` / `server` | ⚠️ 仅限自构建 | 只能加载 HLND2T 自构建的 64 位 `client` / `server` |
| 联机互通（原版客户端 → HLND2T 服务端） | Steam 原版 GoldSrc 10210 客户端 → HLND2T 服务端 | ✅ OK | 无论 32 位还是 64 位服务端均支持 |
| 联机互通（原版客户端 → HLND2T 服务端） | Steam 原版 GoldSrc 8684 客户端 → HLND2T 服务端 | ✅ OK | 无论 32 位还是 64 位服务端均支持 |
| 联机互通（原版客户端 → HLND2T 服务端） | Steam 原版 Sven Co-op 5.26 客户端 → HLND2T 服务端 | ✅ OK | 无论 32 位还是 64 位服务端均支持 |
| 联机互通（原版客户端 → HLND2T 服务端） | 旧版 P47 协议 GoldSrc 客户端 → HLND2T 服务端 | ❌ 不支持 | 无论 32 位还是 64 位服务端均不支持 |
| 联机互通（HLND2T 客户端 → 原版服务端） | HLND2T 客户端 → Steam 原版 GoldSrc 10210 服务端 | ✅ OK | 无论 32 位还是 64 位客户端均支持 |
| 联机互通（HLND2T 客户端 → 原版服务端） | HLND2T 客户端 → Steam 原版 GoldSrc 8684 服务端 | ✅ OK | 无论 32 位还是 64 位客户端均支持 |
| 联机互通（HLND2T 客户端 → 原版服务端） | HLND2T 客户端 → Steam 原版 Sven Co-op 5.26 服务端 | ✅ OK | 无论 32 位还是 64 位客户端均支持 |
| 联机互通（HLND2T 客户端 → 原版服务端） | HLND2T 客户端 → 旧版 P47 协议 GoldSrc 服务端 | ❌ 不支持 | 无论 32 位还是 64 位客户端均不支持 |
| MetaHookSv 兼容性 | 32 位 HLND2T 客户端 | ⚠️ 理论支持 | 理论上支持，但是不提供 gamedata |
| MetaHookSv 兼容性 | 64 位 HLND2T 客户端 | ❌ 不支持 | MetaHookSv 没有 64 位支持 |
