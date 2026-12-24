# 原版 GoldSrc Bug 修复记录

本文件记录 HLND2T 修复的原版 GoldSrc 中的每一个 BUG。

### 在服务器中，有玩家在列车、移动平台上面时，玩家模型经过网络预测插值的位置会疯狂抖动

- 原版 GoldSrc 中，平台实体与乘员的绘制位置、`cl_vsmoothing` 平滑相机以及按 `ex_interp` 插值的其他玩家使用不同的时钟，每收到一个快照就会相互跳动；第一人称观察平台上的玩家时，观察者也不随平台移动，相机相对车厢抖动。
- 修复：平台、乘员和相机统一使用 `cl_vsmoothing` 之前的同一位姿绘制，其他玩家按平台局部坐标插值，观察者的视线直接取被观察者在平台上绘制的位置。

### 高帧率下开火/循环动画的事件重复派发，武器计时截断导致客户端重复开火

- 原版 GoldSrc 的 `R_StudioClientEvents` 每帧只按本帧时间计算事件窗口，不沿用上一帧的窗口终点：单人模式下 `cl.time` 为 float 量化，开火那一帧的事件窗口终点为 0，下一帧窗口起点会落到 0 稍下方，导致帧 0 的事件再次派发（实测约 74 次射击中有 34 次重复开火动画或音效）。武器计时以 1 ms 为单位向 0 截断，服务器剩余不足 1 ms 时客户端收到 0，比服务器早一条命令开火；确认后从服务器状态重新预测时又因 `runfuncs` 再开一枪。
- 修复：事件窗口按实体的每个模型记录上一帧终点并首尾相接，循环序列回绕、网络量化容差与重新开始动画分别处理；武器计时发送时取不小于原值的整毫秒，服务端与客户端都对齐到整毫秒。

### `de_piranesi` 回合重置时 `multi_manager` 循环重入，非可靠数据报溢出导致服务器进程终止

- 原版 GoldSrc 的 `CMultiManager::Restart` 同步重置所有目标并忽略正常触发时的延迟，`de_piranesi` 中 `snd1a` 与 `snd1b` 互相指向，每次遍历都反复重置 89 个环境音实体；同时 `SV_SpawnServer` 未给非可靠数据报设置 `FSB_ALLOWOVERFLOW`，写满后 `SZ_GetSpace` 直接终止进程。`PF_MessageEnd_I` 的容量检查只计广播负载，`RegUserMsg` 同一帧两个调用方注册同名消息会得到两个 ID，`WriteDest_Parm` / `PF_MessageBegin_I` 在 `MSG_PVS_R` 和 origin 为空时也存在错误。
- 修复：回合重置只跳过当前调用链中正在重置的 manager，保留其他目标；非可靠数据报允许溢出并在分发前丢弃整份溢出数据报；广播容量计入消息头长度，重复注册返回已有 ID。

### 玩家通过 UDP 下载文件时，主线程压缩 `.ztmp` 导致整个服务器停顿

- 原版 GoldSrc 的 `Netchan_CreateFileFragments` 在缺少当前 `.ztmp` 且开启 `sv_filetransfercompression` 时，在主线程读入整个文件并用 BZip2 压缩写出缓存，8 MiB 文件约耗时 143 ms，期间整个服务器停顿。
- 修复：文件下载请求按顺序等待后台工作线程生成压缩缓存，缓存就绪后再创建分片，主线程只复用当前缓存，没有时发送原始数据；另外拒绝空文件的下载（原版对空文件不建任何分片却返回成功，客户端既收不到文件也收不到失败通知）。

### 玩家在游戏内输入 `reconnect` 后一直停在加载界面

- 原版 GoldSrc 的 `Host_Reconnect_f` 只清空 netchan 并发送 `new`，而服务端 `SV_New_f` 在该连接已应答过 `new` 时忽略重复的 `new`，玩家手动输入 `reconnect` 后客户端一直停留在加载界面；同一地址再次连接复用原槽位时，旧连接的已应答标记也会残留。
- 修复：区分服务端换图下发的 `reconnect` 与用户控制台/配置输入，后者改为执行 `retry` 重新走 challenge 与 connect，对原版服务器同样适用；listen server 房主的 loopback 连接先重置本机服务端签入状态再发送 `new`；接受新连接时同时清空旧签入标记。

### `CL_EntityTeleported` 检测不到朝坐标轴负方向的瞬移

- 原版 GoldSrc 的 `CL_EntityTeleported` 比较带符号的坐标差，朝坐标轴负方向的瞬移检测不到，实体（以及平台带着的玩家）会在瞬移前后的位置之间插值。
- 修复：按各轴位移的绝对值判断瞬移。

### 多人游戏中客户端 `physent` 的非玩家槽位残留 `player` 标志

- 原版 GoldSrc 的 `CL_AddStateToEntlist` 只在实体属于玩家时写入 `pe->player`，非玩家不写也不清零；`CL_AddStateToEntlist` / `CL_SetSolidPlayers` 把玩家追加在实体之后，下一帧实体变多时门、平台等落进这些槽位后 `player` 仍为真，`PM_CheckStuck` 会按“卡在另一个玩家里”处理，按 `player` 过滤的追踪回调也会穿过它们。
- 修复：对非玩家槽位清掉 `player` 标志，与服务端保持一致。

### 多处实体编号与模型编号越界读取/越界写入，以及异常实体编号导致客户端退出

- 原版 GoldSrc 中，`CL_GetModelByIndex` 只检查上界，负索引会读到 `cl.model_precache` 之前的内存；`CL_Parse_SetView` 把 `svc_setview` 的实体编号直接写进 `cl.viewentity`，负数或过大编号会导致每帧读到实体表外；`R_GetBeamAttachmentEntity` 对 `& 0xFFF` 后的编号直接索引 `cl_entities`；decal、`TE_FIZZ`、`SND_MoveMouth`、`GetEntityIllum`、`R_GetAttachmentPoint`、客户端 DLL 事件发出的声音等同样缺少边界检查；decal 和 `TE_FIZZ` 对越界实体编号还会调用 `Sys_Error`，服务器一条临时实体消息就能让客户端退出。
- 修复：统一对模型、实体、attachment 编号做范围检查，越界时返回空/默认值或跳过该效果，decal / `TE_FIZZ` 的越界实体编号报告后跳过而不是终止客户端；相关网络消息在读取完整字段后再做检查，避免跳过时消息流错位。

### 自定义喷漆 `custom.hpk` 反复整体复制，资源注册泄露与重复通知

- 原版 GoldSrc 把自定义喷漆存为 `custom.hpk` 的 lump，每增删一个 lump 都复制整个包并改名，收到的喷漆先放内存队列，落盘时整包重写；`tempdecal.wad` 不论大小都会作为资源登记，大小不合法时服务端随后仍请求一次不可能成功的上传；`SV_RegisterResources` 对每项资源重建整条 customization 链表，导致旧节点和缓冲区泄漏，并对同一资源重复触发 `pfnPlayerCustomization`。
- 修复：每个喷漆以独立缓存文件原子写入并校验大小与 MD5，按总大小上限从最旧文件删除；不合法尺寸不登记；资源列表每批只重建一次并按 MD5 去重，重建前释放旧链表。

### GameUI 配置读写与服务器设置的多个缺陷

- 原版 GoldSrc 的 GameUI 存在多处配置错误：`settings.scr` / `user.scr` 的 LIST 条目在选中和写回时把选项值当作序号使用，选项值不等于序号时保存错误或重开选错；Condition Zero 的 Create Server 把 `CSBotConfig.vdf` 中所有键都当作 cvar 发送，手动加入的 `sv_use_steam_networking` 等会覆盖启动参数；Steam Networking 复选框按 `(int)cvar != 0` 判断，与引擎的 `> 0` 不一致；Counter-Strike 与 Half-Life 客户端在 `CHud::VidInit` 不结束上一张地图的中场休息状态，换图后服务器下发的队伍菜单被丢弃，只能手动 `chooseteam`。
- 修复：LIST 条目改存选项序号并按值匹配当前 cvar；Condition Zero 只发送 `bot_` 开头的键；复选框统一按 `> 0` 勾选；`VidInit` 时结束上一张地图的中场休息状态。
