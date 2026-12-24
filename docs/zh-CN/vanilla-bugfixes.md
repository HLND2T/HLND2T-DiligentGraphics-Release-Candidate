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

### 客户端在服务器处于 intermission 状态时加入，模拟状态停留在世界原点

- 原版 GoldSrc 的 `CL_Parse_Intermission` 只设置 `cl.intermission` 与 `vid.recalc_refdef`。当玩家在服务器处于 intermission 期间加入时，`CL_PredictMove` / `CL_FinishPrediction` 因 `cl.intermission` 提前返回，模拟状态停留在 `cl` 清零后的全零，视图、实体、粒子、声音与 PVS 都以世界原点为准。
- 修复：预测尚未运行时，在收到 intermission 时把最新 clientdata 的 origin、velocity 与 `cl.viewangles` 补齐到模拟状态。

### 不可靠事件延迟位沿用前一个事件，导致无延迟事件被推迟

- 原版 GoldSrc 的 `CL_ParseEvent` 只在循环外清零 `delay`，当事件的延迟位为 0 时沿用同一条消息中前一个事件的延迟；而服务端约定延迟位为 0 表示无延迟，因此带延迟事件之后的无延迟事件会被错误推迟。
- 修复：延迟位为 0 时把延迟重置为 0，与服务端编码一致，连接原版服务端时同样适用。（同一循环中的事件参数 `newargs` 也只在循环外清零，参数全零的事件会沿用前一个事件的参数，该问题原版本仓库仍保留。）

### 模型与事件预缓存表满后查找不存在的名称会越界读取

- 原版 GoldSrc 的 `hudPrecacheEvent` 与 `CL_LoadModel` 只在遇到空槽时停止查找。服务端可把下标写到 `MAX_MODELS - 1` / `MAX_EVENT_SCRIPTS - 1`，客户端不保留终止槽，因此表满后查找不存在的名字会越界读取 `client_state_t` 中紧随其后的成员：`model_precache[MAX_MODELS]` 实际是 `model_precache_count`，被当作指针解引用会崩溃；`event_precache[MAX_EVENT_SCRIPTS]` 落在 `model_precache` 中，可能返回错误下标或崩溃。
- 修复：两个查找循环以表容量为上界，并在遇到空槽时提前停止。

### `va` 的 16 个结果槽步距错误，连续的格式化结果会互相覆盖

- 原版 GoldSrc 的 `va` 在一个 16384 字节数组内轮换 16 个指针，步距却是 16 字节而不是每个结果 1024 字节，每次最多格式化 1024 字节，因此超过 16 字节的结果会被下一次调用覆盖；非 Windows 的 `vsprintf` 还会无界写入。
- 修复：保留 16 个独立的 1024 字节槽，连续 16 次调用的结果互不覆盖；所有平台使用有界格式化并在截断时补齐结尾符。

### `COM_NormalizeAngles` 把超过一圈的角度规范化后仍超出 ±180

- 原版 GoldSrc 的 `COM_NormalizeAngles` 先 `fmod(angle, 360)` 再按原符号减或加 360，所以 721 变成 -359、360 变成 -360，结果仍可能超出 ±180。该函数用于规范化客户端上传的 usercmd 视角、实体角度、事件参数与 Demo 回放视角。
- 修复：先 `fmod`，再按 `fmod` 的结果加减 360，使结果总在 [-180, 180]。

### 位流与消息写读的多个缺陷：位坐标小数丢失、跨字写入错误、位角度溢出、坏读写满缓冲

- 原版 GoldSrc 的消息位流存在多处缺陷：`MSG_WriteBitCoord` 先取整再乘 8，小数位恒为 0，声音原点的 1/8 精度从未写入；`MSG_WriteBits` 跨 32 位字写溢出部分时使用更新后的位位置计算移位量，起始位不在字节边界、宽度不是 8 的倍数时高位写错，与读取端对不上；`MSG_WriteBitAngle` 在 `numbits >= 32` 时计算 `1 << 32` 产生未定义行为，且未先把大角度 `fmod` 到一圈以内，转 int 时溢出；`MSG_ReadBitString` 坏读不退出，`MSG_ReadBits` 恒返回 1，会一直写出 8192 字节静态缓冲，且没有容量检查；`MSG_ReadAngle` 坏读返回非零值而非 0。
- 修复：位坐标按 `1/8` 精度编码；跨字写先保存起始位再更新位置；位角度在 `numbits >= 32` 时报错退出，宽角先 `fmod` 到一圈以内；位字符串在坏读时退出并在存满缓冲后停止写入但继续消费到结尾符；读角度坏读返回 0。

### `SZ_Print` 在空缓冲时读写 `data[-1]`，溢出后仍向外写入

- 原版 GoldSrc 的 `SZ_Print` 在 `cursize` 为 0 时读取 `data[-1]`，该字节为 0 时还会从 `data - 1` 开始写入；溢出时仍无条件 `memcpy`，文本比整个缓冲还长时会写出缓冲末尾。
- 修复：空缓冲按新字符串处理，溢出时不再复制。

### 文件路径与基名处理中的栈缓冲区越界

- 原版 GoldSrc 的 `COM_FileBase` / `COM_LoadFileLimit` 使用固定 32 字节的基名缓冲，接收最长 `MAX_QPATH` 的模型路径时超过 31 个字符会写越界；`COM_ListMaps` / `COM_ParseDirectoryFromCmd` 也无界复制长地图名或目录参数。
- 修复：基名与目录参数按目标容量有界复制并补结尾符，`loadname` 扩大到 `MAX_OSPATH`；过长地图名打印 `Map name too long` 并跳过。

### TGA、BMP 等资产格式解析缺少边界检查

- 原版 GoldSrc 的 `LoadTGA` / `LoadBMP8` / `VGui_LoadBMP` 对畸形文件缺少检查：TGA 的 RLE 包头和包内像素可能越出输入、注释长度未校验、`宽 × 高 × 4` 用 `int` 计算会溢出并绕过容量检查；BMP 的 `bfSize` 不校验、`biClrUsed > 256` 越界写栈上调色板、补齐到 4 字节的行宽乘高可能大于像素数据；VGUI 的行宽对齐 `(pitch + 4) % 4` 在宽度为 1、3 时算错，像素起点固定为 256 项调色板之后。
- 修复：按实际字段解析并校验所有长度、尺寸、溢出与调色板范围，畸形文件只被拒绝并释放已分配缓冲；VGUI BMP 按 `bfOffBits` 定位像素、行宽按 4 字节对齐。

### `titles.txt` 超过 1000 条时让客户端崩溃

- 原版 GoldSrc 的 `TextMessageParse` 在超过 1000 条消息时调用 `Sys_Error`，超大的 `titles.txt` 会直接终止客户端。
- 修复：超过上限时打印警告并保留已解析的 1000 条。

### RCON 失败记录逻辑错误，默认配置下永远不会封禁；日志明文记录密码

- 原版 GoldSrc 的 `SV_AddFailedRcon` 只有空槽才停下复用，命中的地址被跳过，每次失败都写进新空槽并从 0 计数，默认设置下 `sv_rcon_minfailures` 永远不会达到，无法封禁暴力尝试；且 `rcon` 日志把包含明文密码的整条命令写入控制台和服务器日志；密码正确但没有命令时走不到 `Empty rcon` 分支。
- 修复：同一地址复用已有记录并累加失败次数，正确比较失败门槛并在降低上限时截断记录；日志中的密码替换为 `***`；密码正确但无命令时回复 `Empty rcon`。

### `logaddress_add` 添加第二个地址崩溃，`logaddress_del` 删除头节点丢失全部日志地址

- 原版 GoldSrc 的日志地址链表存在缺陷：`logaddress_add` 的去重循环走到 `NULL` 后再写 `list->next`，添加第二个不同地址就崩溃，且不比较尾节点导致重复地址被发两次；`logaddress_del` 删除头节点时直接把 `firstLog` 置空，其余地址全部丢失并泄漏；`logaddress_del` 删除成功后仍打印 `Couldn't find address in list`。
- 修复：正确遍历并比较每个节点、删除头节点时保留其余节点，删除成功后不再打印错误提示。

### 语音数据写入未预留空间，溢出时丢弃该客户端整帧全部不可靠消息

- 原版 GoldSrc 的 `SV_ParseVoiceData` 不检查目标 datagram 的剩余空间就直接写入；客户端 datagram 允许溢出，`SZ_GetSpace` 溢出时会清空整个缓冲区，`SV_SendClientDatagram` 随后丢弃该客户端本帧累积的全部不可靠消息。
- 修复：写入前预检目标 datagram 空间（含预留字节），不足时只跳过这条语音。

### mapcycle 超过 8191 字符导致客户端断开

- 原版 GoldSrc 的 `SV_SendServerinfo` 把超过 8191 个字符的 mapcycle 截到 8191 个字符，而客户端 `MSG_ReadString` 读满 8191 个字符就返回、不读取结尾的 0，客户端把结尾的 0 当作下一条消息类型 `svc_bad` 而断开。
- 修复：截断到 8190 个字符，使结尾符落在读取上限之内。

### NetChannel 分片重组：乱序链表插入错误、越界读与重复释放

- 原版 GoldSrc 的 NetChannel 分片处理存在多处内存错误：分片溢出后把溢出的缓冲留在接收链表上，`cursize` 已被设为超过 1400 的写入长度，之后凑齐时会越过分配块读取；普通分片拼接失败后仍检查 `BZ2` 头并以 `cursize - 4` 解压；文件打开失败时对已在复制循环中释放过的分片再次 `Netchan_FlushIncoming` 造成重复释放；`Netchan_AddBufferToList` 把新缓冲插到 `n` 前面时写成 `pbuf->next = n->next` 丢失 `n`，也从不和表头比较，乱序分片因此丢失、泄漏或排错顺序。
- 修复：溢出后立即丢弃该流；只在拼接成功时解压；文件打开失败只清空链表与就绪标志；按编号有序插入分片（包括插到表头之前）；拼接前用容量检查避免 `net_message` 溢出终止进程。

### `.ztmp` 文件分片传输长度与原始尺寸混淆，解压失败仍写入损坏文件

- 原版 GoldSrc 在命中 `.ztmp` 缓存时把 `filesize` 改成压缩后的大小并公布，接收方（包括官方客户端）按它分配解压缓冲而解压失败；新压缩成功时同样把公布大小改成压缩后大小；接收方不检查解压缓冲是否分配成功，也丢弃 `BZ2_bzBuffToBuffDecompress` 的返回值，解压失败时把解到一半加未初始化内存的数据按公布大小写进下载目录，公布的大小无法分配时还会向空指针解压而崩溃。
- 修复：传输长度与原始尺寸分开，公布的始终是原始尺寸；接收方检查分配与解压返回值，失败时打印错误、释放缓冲并且不写入任何文件。

### 小文件分片首片长度计算错误，压缩副本与空 mapcycle 泄漏

- 原版 GoldSrc 的 `Netchan_CreateFileFragments` 与 `Netchan_CreateFileFragmentsFromBuffer` 先取 `MIN(remaining, chunksize)` 再减去文件头长度，文件比文件头还短时首片长度为负，比 `chunksize` 短的文件被拆成两片；`Netchan_CreateFileFragmentsFromBuffer` 把压缩数据复制进分片后不释放压缩缓冲，每次发送自定义喷图都泄漏一份；`SV_SendServerinfo` 只在 mapcycle 非空时释放文件缓冲，空文件每次登录泄漏 1 字节。
- 修复：首片按 `chunksize - 文件头长度` 计算，放得下的文件一片发完；文件头比 `chunksize` 还长时拒绝发送；发送后释放压缩缓冲，空 mapcycle 也释放。

### 文件系统允许 `..` 路径越出搜索路径，`fallback_dir` 可挂载任意目录

- 原版 GoldSrc 与 SDK 把名字原样拼到搜索路径后面，`../x` 可以读写搜索路径之外的文件；`fallback_dir` 不校验，远程服务器还可经 `svc_sendextrainfo` 向客户端下发目录名，让客户端挂载任意目录。
- 修复：合并路径中的 `.` 与 `dir/..` 后，仍以 `..` 开头、带根名或盘符的路径一律拒绝；`fallback_dir` 只接受单个普通目录名，不合格时打印提示并跳过。

### StuffText 过滤可被制表符、引号、分号等绕过；服务器名中的命令分隔符可注入命令

- 原版 GoldSrc 的 `ValidStuffText` 只把空格、`;` 和换行当作命令边界，且每个被禁命令只检查第一个匹配、按字面带一个空格匹配，`echo hi;\tquit`、`echo hi;"quit"`、`echo hi;alias x quit` 等都能执行受限命令；`S2C_REDIRECT` 与 `CL_Retry_f` 把服务器名拼进 `connect` / `listen` 时也不检查 `;` 或换行，服务器名中可注入额外命令。
- 修复：按命令缓冲实际切分与分词规则检查命令边界、引号和任意位置匹配；服务器名含分隔符时断开连接或拒绝 `retry`。

### `pfnServerExecute` 内同步执行换图/关服命令，导致释放中的实体被继续使用

- 原版 GoldSrc 的 `PF_localexec_I` 直接执行整个命令缓冲区；游戏 DLL 调用它之后还会继续使用服务器实体，引擎返回后也仍持有 edict，此时同步执行 `changelevel`、`disconnect` 等命令会归还 `sv.edicts` 或换上新地图实体，导致后续访问已释放或错误的实体。
- 修复：执行到换图或关服类命令处停止，把该命令及其后的命令留给帧开头执行，与其他延迟命令一样。

### 客户端就绪前 `PF_setview_I` 写入未初始化的 sizebuf 导致崩溃

- 原版 GoldSrc 的 `PF_setview_I` 设置视角实体后无条件向 `client->netchan.message` 写入 `svc_setview`。读档时服务器先激活并运行一帧物理再连接客户端，这一帧里通道尚未初始化，Sven Co-op 的相机实体每次 think 调用 `SET_VIEW` 会触发 `SZ_GetSpace: Tried to write to an uninitialized sizebuf_t` 并崩溃。
- 修复：照旧记录视角实体，但客户端既不 `active` 也不 `spawned` 时跳过写入。

### 网络用户消息分发共用静态缓冲，hook 重入时内层消息覆盖外层数据

- 原版 GoldSrc 的 `DispatchUserMsg` 把每条网络用户消息读进同一个函数内 `static buffer`，再交给客户端 DLL 处理函数。用户消息经 GoldSrcExt hook 链分发，hook 在调用原函数前再分发一条消息时，内层消息的读取会覆盖外层消息字节，外层处理函数收到错误的名字、长度与内容。
- 修复：每次分发使用独立的局部缓冲区。

### 客户端 DLL 重复注册 cvar 时泄漏，被拒绝的 cvar 保留 DLL 字面量导致 `Z_Free` 崩溃

- 原版 GoldSrc 的 `hudRegisterVariable` 总是新分配一个 cvar 结构体，同名 cvar 已存在时客户端拿到未登记的副本、结构体也泄漏；`Cvar_RegisterVariable` 在名字已存在或与命令重名时直接拒绝，不把 `string` 拷贝进 zone，而游戏 DLL 的 cvar `string` 是 DLL 内字面量，之后 `Cvar_DirectSet` 对它 `Z_Free` 会以 `Z_Free: freed a pointer without ZONEID` 崩溃。
- 修复：重复注册时返回已登记的 cvar；被拒绝的 cvar 也先拿到 zone 拷贝。

### `R_StudioProcessGait` 用越界的 gait 序列索引 `seqdesc`

- 原版 GoldSrc 的 `R_StudioProcessGait` 直接用 `pplayer->gaitsequence` 索引 `seqdesc`，不检查上界；客户端模型的序列数少于服务端下发的 gait 序列号时（例如自定义玩家模型），会越界读取 `fps` / `linearmovement` / `numframes`，算出的 `gaitframe` 还会跨帧累加。
- 修复：取 `seqdesc` 前把超出序列数的 gait 序列改成 0，与客户端 `StudioProcessGait` 一致。

### 玩家换色重染只支持 11 个 skin 槽，且换色后丢失 masked 透明

- 原版 GoldSrc 的 `MAX_REMAP_SKINS` 为 11，第 11 号起的重染纹理与第 0 号共用一个 `skin_t` 槽，缓存只比较模型与颜色而不比较纹理索引，因此这些纹理会绑到第 0 号纹理的重染结果上；重染纹理加载时不带 masked 标志，可换色且带 `STUDIO_NF_MASKED` 的纹理在换色后丢失透明。
- 修复：支持 `MAX_SKINS`（32）个独立重染槽，越界回退原纹理；重染时按 `STUDIO_NF_MASKED` 选择带透明纹理。

### `-ad` 替换纹理尺寸不匹配时仍直接使用，导致越界读取

- 原版 GoldSrc 的 `Mod_AdSwap` 不检查 `ad_wad` 中 `img` 的尺寸，直接返回其像素和调色板，`Mod_LoadTextures` 按 BSP 中 `DEFAULT` 纹理的宽高上传，尺寸不同时越界读取。
- 修复：只在 `img` 与 `DEFAULT` 宽高相同时替换，否则打印报告并保留原纹理；缓存图像与 WAD 目录同样做完整性校验。

### VGUI 全屏光标位置反方向换算；窗口模式 `BaseUI.Paint` 传入桌面坐标

- 原版 GoldSrc 的 `SurfaceSetCursorPos` 在全屏时对传入的视频模式坐标再做一次读取方向的换算，再交给需要窗口坐标的 `SDL_WarpMouseInWindow`，渲染分辨率低于桌面时鼠标落点约偏一半；`VGuiWrap2_Paint` 在窗口模式下把窗口的桌面坐标作为 `x, y` 传给 `IBaseUI::Paint`，使用该坐标偏移的插件会画到输出之外。
- 修复：光标位置调用读取方向换算的逆运算；`BaseUI.Paint` 两种模式都传 `0, 0`。

### VGUI 嵌套 `pushMakeCurrent` 返回后丢失父级裁剪与平移

- 原版 GoldSrc 的 `EngineSurface::pushMakeCurrent` 只保存全局 scissor，push 前不提交父级未 flush 的文字；`popMakeCurrent` 无条件关闭 scissor，嵌套返回后父面板丢失裁剪，父级文字也会按子级的平移与裁剪提交。
- 修复：维护状态栈，push 先提交父级文字再压入平移与裁剪，pop 恢复父状态。

### VGUI 字体缓存越界、新页未清空、下划线宽度与自定义字体注册缺陷

- 原版 GoldSrc 的 `CFontTextureCache` 在字高 ≥128 时用 -1 下标访问当前页；新页只清零了指针大小而非整页字节；下划线字体的字形宽度缓存与实际绘制宽度不一致；`AddCustomFontFile` 在 Windows 上用相对路径注册并在关闭时无法注销、Linux 上未真正注册字体；`VGUI2_DrawStringReverseClient` 对空串或单字从字符串前越界读取；`VGUI2_Draw_CharacterAdd` 写入的颜色会泄漏给后续未重设颜色的绘制调用。
- 修复：补齐与 SDK 一致的页类型和字高上限；新页整页清零后上传；下划线字体按实际宽度缓存；自定义字体按本地路径注册并可正确注销；修正越界读取与颜色状态。

### VGUI 输入把右 Shift 映射为左 Shift，小键盘回车始终不能确认对话框

- 原版 GoldSrc 的修饰键同步把 `KMOD_RSHIFT` 映射成左 Shift（左右 Alt、Ctrl、Win 均正确区分），属于笔误，按住右 Shift 会让 `IsKeyDown(KEY_LSHIFT)` 为真；`m_bTranslateExtendedKeys` 只在构造函数和设置函数中被写入，从未被读取，小键盘回车始终报 `KEY_PAD_ENTER`，无法在对话框中确认。
- 修复：两套输入同步保留 `KEY_RSHIFT` 并只发 Pressed/Released；开关为真时把 `KEY_PAD_ENTER` 翻译为 `KEY_ENTER`。

### GameUI 启动前控制台消息只回放第一条，GameUI 加载路径固定为 `valve`

- 原版 GoldSrc 的启动前控制台缓冲在每条消息后都追加 `\0`，启动回放只打印到第一条；`CBaseUI::Initialize` 固定用 `cl_dlls\GameUI.dll` / `cl_dlls/gameui.so` 的相对路径，mod 目录自带的 GameUI 无法优先加载；`VGuiWrap_SetVisible` 的两个分支都设为可见。
- 修复：启动前消息统一追加一次结尾符后完整回放；GameUI 经 `COM_ExpandFilename` 在搜索路径中解析，mod 自带版本优先；根面板可见性按 `state != 0` 设置。
