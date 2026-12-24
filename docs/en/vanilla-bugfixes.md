# Vanilla GoldSrc Bug Fixes

This document records each bug in vanilla GoldSrc that HLND2T has fixed.

### On a server, player models jitter wildly at their network-predicted interpolated positions while riding trains or moving platforms

- In vanilla GoldSrc, the drawn pose of platform entities and their riders, the `cl_vsmoothing`-smoothed camera, and other players interpolated by `ex_interp` follow different clocks, so they jump relative to each other on every snapshot; when spectating a player on a platform in first person, the observer does not move with the platform and the camera jitters relative to the carriage.
- Fix: platforms, riders, and the camera are drawn at one shared pose before `cl_vsmoothing`, other players are interpolated in platform-local coordinates, and an observer's view uses the drawn position of the observed player on the platform.

### At high frame rates, firing/looping animation events are dispatched twice, and truncated weapon timers make the client fire twice

- In vanilla GoldSrc, `R_StudioClientEvents` computes each frame's event window from the current frame's time alone instead of continuing from the previous window's end. In single player `cl.time` is float-quantized, so the firing frame's window ends at 0 and the next frame's window starts slightly below 0, dispatching frame 0's events again (measured: 34 of 74 shots had duplicate firing animations or sounds). Weapon timers are truncated toward zero in 1 ms steps, so when the server has less than 1 ms left the client receives 0 and fires one command early; when the server state is re-predicted after acknowledgement, the client fires again because of `runfuncs`.
- Fix: each model records the previous event window's end and chains windows end to start, handling loop wraparound, network quantization tolerance, and animations that truly restart separately; weapon timers are sent as the whole millisecond not less than the timer, and both server and client align timers to whole milliseconds.

### On `de_piranesi`, round restarts re-enter `multi_manager` in a loop and overflowing unreliable datagrams terminate the server process

- In vanilla GoldSrc, `CMultiManager::Restart` synchronously resets all targets and ignores normal trigger delays; in `de_piranesi`, `snd1a` and `snd1b` point at each other, so every traversal resets 89 ambient sound entities repeatedly. Also `SV_SpawnServer` does not set `FSB_ALLOWOVERFLOW` on the unreliable datagram, so when it fills, `SZ_GetSpace` terminates the process. `PF_MessageEnd_I` counts only payload bytes in its capacity check, `RegUserMsg` returns two IDs when two callers register the same name in one frame, and `WriteDest_Parm` / `PF_MessageBegin_I` misbehave for `MSG_PVS_R` and an empty origin.
- Fix: round restarts skip only the manager currently being reset in the call chain while keeping other targets; the unreliable datagram is allowed to overflow and an overflowed datagram is discarded before dispatch; broadcast capacity includes message headers, and duplicate registration returns the existing ID.

### When players download files over UDP, main-thread `.ztmp` compression freezes the entire server

- In vanilla GoldSrc, `Netchan_CreateFileFragments` reads the whole file, compresses it with BZip2, and writes the cache on the main thread when the current `.ztmp` is missing and `sv_filetransfercompression` is on; an 8 MiB file takes about 143 ms, during which the entire server stalls.
- Fix: file download requests wait in order for a background worker thread to produce the compressed cache, and fragments are created once it is ready; the main thread only reuses the current cache and sends raw data when there is none. Empty files are refused as well (vanilla creates no fragments for an empty file yet reports success, so the client receives neither a file nor a failure notice).

### Typing `reconnect` in the game leaves the client stuck on the loading screen

- In vanilla GoldSrc, `Host_Reconnect_f` only clears the netchan and sends `new`, while the server's `SV_New_f` ignores a repeated `new` when that connection has already answered one, so a manual `reconnect` leaves the client stuck on the loading screen. When a reconnect from the same address reuses the old slot, the old connection's answered flag also remains.
- Fix: `reconnect` sent by the server on map change is distinguished from user console/config input; the latter runs `retry` to repeat the challenge and connect handshake, and works with vanilla servers too. A listen server host's loopback connection resets the local server's signon state before sending `new`, and accepting a new connection clears the old signon flags.

### `CL_EntityTeleported` fails to detect teleports toward the negative axes

- In vanilla GoldSrc, `CL_EntityTeleported` compares signed coordinate deltas, so a teleport toward a negative axis direction is not detected, and the entity (and players carried by platforms) is interpolated between its pre- and post-teleport positions.
- Fix: teleportation is detected from the absolute displacement on each axis.

### Non-player `physent` slots keep a stale `player` flag on multiplayer clients

- In vanilla GoldSrc, `CL_AddStateToEntlist` writes `pe->player` only when the entity is a player and never clears it otherwise. Players are appended after entities by `CL_SetSolidPlayers`, so when the next frame has more entities, doors and platforms that land in those slots still have `player` set; `PM_CheckStuck` treats a stuck player as stuck inside another player, and trace callbacks filtering by `player` pass through them.
- Fix: non-player slots clear the `player` flag, matching the server.

### Several out-of-bounds entity/model index reads and writes, and bad entity indices terminating the client

- In vanilla GoldSrc, `CL_GetModelByIndex` only checks the upper bound, so a negative index reads memory before `cl.model_precache`; `CL_Parse_SetView` writes the `svc_setview` entity index straight into `cl.viewentity`, and a negative or oversized index makes every frame read outside the entity table; `R_GetBeamAttachmentEntity` indexes `cl_entities` directly with the `& 0xFFF` index; decals, `TE_FIZZ`, `SND_MoveMouth`, `GetEntityIllum`, `R_GetAttachmentPoint`, and sounds emitted by client DLL events all lack bounds checks; decals and `TE_FIZZ` even call `Sys_Error` on an out-of-range entity index, so a single temporary-entity message from the server can terminate the client.
- Fix: model, entity, and attachment indices are range-checked consistently, returning null/default or skipping the effect on out-of-range input; out-of-range decal / `TE_FIZZ` entity indices are reported and skipped instead of terminating the client; related network messages are checked only after all fields are read so skipping cannot desync the message stream.

### Custom spray `custom.hpk` is repeatedly copied in full, and resource registration leaks and notifies twice

- In vanilla GoldSrc, custom sprays are stored as lumps in `custom.hpk`; every added or removed lump copies the whole package and renames it, received sprays wait in an in-memory queue, and the whole package is rewritten on flush. `tempdecal.wad` is registered as a resource regardless of size, and the server then requests an upload that cannot succeed; `SV_RegisterResources` rebuilds the whole customization list for every resource, leaking old nodes and buffers and firing `pfnPlayerCustomization` repeatedly for the same resource.
- Fix: each spray is written atomically to its own cache file and validated by size and MD5, and files are evicted oldest-first when the total size limit is exceeded; invalid sizes are not registered; each resource batch rebuilds the list once with MD5 deduplication and frees the old list before rebuilding.

### GameUI config read/write and server setup defects

- Vanilla GoldSrc's GameUI has several config bugs: LIST entries in `settings.scr` / `user.scr` treat option values as indices on selection and write-back, so saving is wrong or reopening selects the wrong entry when values differ from indices; Condition Zero's Create Server sends every key in `CSBotConfig.vdf` as a cvar, so an added `sv_use_steam_networking` etc. overrides the launch command; the Steam Networking checkbox tests `(int)cvar != 0`, inconsistent with the engine's `> 0`; the Counter-Strike and Half-Life clients do not leave the previous map's intermission in `CHud::VidInit`, so the team menu sent by the server after a map change is dropped and only `chooseteam` works.
- Fix: LIST entries store the option index and match the current cvar value against option values; Condition Zero sends only keys starting with `bot_`; the checkbox checks `> 0`; `VidInit` leaves the previous map's intermission.

### Joining a server that is in intermission leaves the simulation state at the world origin

- Vanilla GoldSrc's `CL_Parse_Intermission` only sets `cl.intermission` and `vid.recalc_refdef`. When a player joins while the server is in intermission, `CL_PredictMove` / `CL_FinishPrediction` return early because of `cl.intermission`, so the simulation state stays all zero after `cl` is cleared, and the view, entities, particles, sounds, and PVS are all based on the world origin.
- Fix: when prediction has not run yet, receiving intermission copies the latest clientdata's origin, velocity, and `cl.viewangles` into the simulation state.

### Unreliable event delay carries over from the previous event, postponing non-delayed events

- Vanilla GoldSrc's `CL_ParseEvent` clears `delay` only once outside the loop, so an event with the delay bit 0 inherits the previous event's delay in the same message. The server protocol defines delay bit 0 as no delay, so a non-delayed event after a delayed one is wrongly postponed.
- Fix: a zero delay bit resets the delay to 0, matching the server encoding and also applying when connecting to vanilla servers. (Event argument `newargs` are also cleared only outside the loop, so an event with all-zero arguments inherits the previous event's arguments; that issue remains unchanged.)

### Lookup of a missing name in full model/event precache tables reads out of bounds

- Vanilla GoldSrc's `hudPrecacheEvent` and `CL_LoadModel` stop searching only on an empty slot. The server can write indices up to `MAX_MODELS - 1` / `MAX_EVENT_SCRIPTS - 1`, and the client keeps no terminator slot, so looking up a missing name in a full table reads past into following members of `client_state_t`: `model_precache[MAX_MODELS]` is actually `model_precache_count`, which crashes when dereferenced as a pointer; `event_precache[MAX_EVENT_SCRIPTS]` lies in `model_precache`, which may return a wrong index or crash.
- Fix: both lookup loops bound by the table capacity and stop early on an empty slot.

### `va`'s 16 result slots have the wrong stride, so consecutive formatting results overwrite each other

- Vanilla GoldSrc's `va` rotates 16 pointers in a 16384-byte array with a stride of 16 bytes instead of 1024 bytes per result, formatting up to 1024 bytes each time, so results longer than 16 bytes are overwritten by the next call; the non-Windows `vsprintf` also writes unbounded.
- Fix: 16 independent 1024-byte slots keep 16 consecutive call results intact; all platforms use bounded formatting and append a terminator when truncated.

### `COM_NormalizeAngles` leaves angles beyond one turn outside ±180 after normalizing

- Vanilla GoldSrc's `COM_NormalizeAngles` first does `fmod(angle, 360)` and then subtracts or adds 360 according to the original sign, so 721 becomes -359 and 360 becomes -360, still outside ±180. The function normalizes usercmd view angles uploaded by the client, entity angles, event arguments, and demo playback view angles.
- Fix: `fmod` first, then add or subtract 360 based on the `fmod` result, so the result is always in [-180, 180].

### Multiple message bit-stream defects: lost bit-coord fraction, wrong cross-word writes, bit-angle overflow, corrupted read filling the buffer

- Vanilla GoldSrc's message bit stream has several defects: `MSG_WriteBitCoord` rounds before multiplying by 8, so the fraction is always 0 and the 1/8 precision of sound origins is never written; `MSG_WriteBits` computes the shift for the spill into the next 32-bit word from the updated bit position, so high bits are wrong when the start bit is not on a byte boundary or the width is not a multiple of 8, disagreeing with the reader; `MSG_WriteBitAngle` computes `1 << 32` when `numbits >= 32` (undefined behavior) and does not `fmod` large angles to one turn before converting to int, overflowing; `MSG_ReadBitString` does not stop on a read error, `MSG_ReadBits` keeps returning 1, and it keeps writing the 8192-byte static buffer with no capacity check; `MSG_ReadAngle` returns a non-zero value instead of 0 on a read error.
- Fix: bit coordinates encode 1/8 precision; cross-word writes save the start bit before updating the position; bit angles with `numbits >= 32` error out, and wide angles are `fmod`-ed to one turn first; bit strings stop on read error and stop writing after filling the buffer while still consuming up to the terminator; read angles return 0 on a read error.

### `SZ_Print` reads/writes `data[-1]` on an empty buffer and writes past the buffer on overflow

- Vanilla GoldSrc's `SZ_Print` reads `data[-1]` when `cursize` is 0 and starts writing from `data - 1` if that byte is 0; on overflow it still `memcpy`s unconditionally, writing past the end of the buffer when the text is longer than the whole buffer.
- Fix: an empty buffer is treated as a new string, and nothing is copied on overflow.

### Stack buffer overflows in file path and base name handling

- Vanilla GoldSrc's `COM_FileBase` / `COM_LoadFileLimit` use a fixed 32-byte base-name buffer, overflowing when a model path up to `MAX_QPATH` has a base name longer than 31 characters; `COM_ListMaps` / `COM_ParseDirectoryFromCmd` also copy long map names or directory arguments without bounds.
- Fix: base names and directory arguments copy bounded by the destination capacity with a terminator, and `loadname` is enlarged to `MAX_OSPATH`; overly long map names print `Map name too long` and are skipped.

### TGA, BMP and other asset format parsers lack bounds checks

- Vanilla GoldSrc's `LoadTGA` / `LoadBMP8` / `VGui_LoadBMP` lack checks on malformed files: TGA RLE packet headers and pixels can read past the input, the comment length is not validated, and `width × height × 4` computed in `int` overflows and bypasses the capacity check; BMP `bfSize` is not validated, `biClrUsed > 256` overflows the palette on the stack, and the 4-byte-aligned row width times height can exceed the pixel data; VGUI's row-width alignment `(pitch + 4) % 4` is wrong for widths 1 and 3, and the pixel start is fixed after a 256-entry palette.
- Fix: parse by the actual fields and validate all lengths, dimensions, overflow, and palette ranges, rejecting malformed files and freeing allocated buffers; VGUI BMP locates pixels by `bfOffBits` and aligns rows to 4 bytes.

### More than 1000 entries in `titles.txt` crashes the client

- Vanilla GoldSrc's `TextMessageParse` calls `Sys_Error` when there are more than 1000 messages, so an oversized `titles.txt` terminates the client.
- Fix: print a warning and keep the first 1000 parsed entries.

### RCON failure recording is broken and never bans under default settings; passwords are logged in plain text

- Vanilla GoldSrc's `SV_AddFailedRcon` only stops on an empty slot, skipping a matching address and writing a new slot counted from 0 on every failure, so `sv_rcon_minfailures` is never reached under default settings and brute-force attempts are never banned. The `rcon` log also writes the whole command including the plain-text password to the console and server log, and a correct password with no command never reaches the `Empty rcon` branch.
- Fix: reuse and accumulate the existing record for the same address, compare the failure threshold correctly and truncate records when the limit is lowered; replace the password in the log with `***`; reply `Empty rcon` when the password is correct but no command is given.

### `logaddress_add` crashes when adding a second address, and `logaddress_del` loses all log addresses when deleting the head

- Vanilla GoldSrc's log-address list has defects: `logaddress_add`'s deduplication loop reaches `NULL` before writing `list->next`, crashing as soon as a second distinct address is added, and does not compare the tail node so a duplicate address is logged twice; `logaddress_del` sets `firstLog` to null when deleting the head, losing and leaking all remaining addresses; a successful `logaddress_del` still prints `Couldn't find address in list`.
- Fix: traverse and compare every node, keep the remaining nodes when deleting the head, and do not print the error after a successful deletion.

### Voice data is written without reserving space, and overflow drops all unreliable messages for that client in the frame

- Vanilla GoldSrc's `SV_ParseVoiceData` writes into the target datagram without checking remaining space; the client datagram allows overflow, and `SZ_GetSpace` clears the whole buffer on overflow, after which `SV_SendClientDatagram` discards all unreliable messages accumulated for that client in the frame.
- Fix: check the remaining datagram space (including reserved bytes) before writing and skip only this voice packet when it is insufficient.

### mapcycle over 8191 characters disconnects the client

- Vanilla GoldSrc's `SV_SendServerinfo` truncates a mapcycle over 8191 characters to 8191 characters, while the client's `MSG_ReadString` returns after reading 8191 characters without reading the terminating 0, so the client treats the trailing 0 as message type `svc_bad` and disconnects.
- Fix: truncate to 8190 characters so the terminator falls within the read limit.

### NetChannel fragment reassembly: out-of-order list insertion bug, out-of-bounds reads, and double free

- Vanilla GoldSrc's NetChannel fragment handling has several memory errors: after a fragment overflow, the overflowed buffer stays on the receive list with `cursize` already set above 1400, so completing the stream reads past the allocated block; after a normal fragment assembly failure it still checks the `BZ2` header and decompresses with `cursize - 4`; when a file fails to open it calls `Netchan_FlushIncoming` again on fragments already freed in the copy loop, double-freeing; `Netchan_AddBufferToList` inserts a new buffer before `n` with `pbuf->next = n->next` (losing `n`) and never compares against the head, so out-of-order fragments are lost, leaked, or misordered.
- Fix: drop the stream immediately after overflow; decompress only on successful assembly; on file open failure clear only the list pointers and ready flag; insert fragments ordered by index (including before the head); check capacity before assembly so `net_message` overflow cannot terminate the process.

### `.ztmp` file fragment transmission size confused with original size; failed decompression writes corrupted files

- Vanilla GoldSrc changes `filesize` to the compressed size and announces it when a `.ztmp` cache is hit, so receivers (including official clients) allocate the decompression buffer from it and fail to decompress; newly compressed files also announce the compressed size; the receiver does not check whether the decompression buffer was allocated and ignores the `BZ2_bzBuffToBuffDecompress` return value, writing half-decompressed plus uninitialized memory to the download directory on failure, and crashing by decompressing to a null pointer when the announced size cannot be allocated.
- Fix: transmission length and original size are tracked separately and the original size is always announced; the receiver checks allocation and decompression results, prints an error, frees buffers, and writes nothing on failure.

### Small files compute the first fragment length wrong; compressed copies and empty mapcycle leak

- Vanilla GoldSrc's `Netchan_CreateFileFragments` and `Netchan_CreateFileFragmentsFromBuffer` take `MIN(remaining, chunksize)` and then subtract the file header length, so a file shorter than the header has a negative first fragment length and a file shorter than `chunksize` is split into two fragments; `Netchan_CreateFileFragmentsFromBuffer` copies the compressed data into fragments and never frees the compressed buffer, leaking one per custom spray; `SV_SendServerinfo` frees the mapcycle buffer only when it is non-empty, leaking 1 byte per signon for an empty file.
- Fix: compute the first fragment as `chunksize - header length` so files that fit become one fragment; refuse to send when the header is longer than `chunksize`; free the compressed buffer after sending and free an empty mapcycle too.

### The file system allows `..` paths outside the search path; `fallback_dir` can mount arbitrary directories

- Vanilla GoldSrc and the SDK concatenate names onto search paths verbatim, so `../x` can read and write files outside the search path; `fallback_dir` is not validated, and a remote server can also send a directory name to clients via `svc_sendextrainfo` to mount arbitrary directories.
- Fix: after merging `.` and `dir/..`, reject any path that still starts with `..`, has a root name, or has a drive letter; `fallback_dir` accepts only a single plain directory name and prints a notice and skips otherwise.

### StuffText filtering can be bypassed with tabs, quotes, semicolons, etc.; command separators in server names inject commands

- Vanilla GoldSrc's `ValidStuffText` treats only space, `;`, and newline as command boundaries, checks only the first match for each forbidden command, and matches with a literal trailing space, so `echo hi;\tquit`, `echo hi;"quit"`, `echo hi;alias x quit`, etc. can run restricted commands; `S2C_REDIRECT` and `CL_Retry_f` also do not check for `;` or newlines when concatenating the server name into `connect` / `listen`, so a server name can inject extra commands.
- Fix: check command boundaries, quotes, and matches at any position using the actual command buffer splitting and tokenizing rules; disconnect or refuse `retry` when a server name contains a separator.

### `pfnServerExecute` executes map-change/shutdown commands synchronously, leaving freed entities in use

- Vanilla GoldSrc's `PF_localexec_I` executes the whole command buffer directly; the game DLL continues using server entities after calling it and the engine still holds edicts after returning, so synchronously executing `changelevel`, `disconnect`, etc. returns `sv.edicts` or swaps in new map entities, causing later access to freed or wrong entities.
- Fix: stop at map-change or shutdown commands, leaving them and later commands for the frame-start command buffer execution, like other deferred commands.

### `PF_setview_I` writes to an uninitialized sizebuf before the client is ready, crashing

- Vanilla GoldSrc's `PF_setview_I` unconditionally writes `svc_setview` to `client->netchan.message` after setting the view entity. When loading a save the server activates and runs one frame of physics before connecting the client, so the channel is not yet initialized in that frame; Sven Co-op's camera entity calling `SET_VIEW` on every think triggers `SZ_GetSpace: Tried to write to an uninitialized sizebuf_t` and crashes.
- Fix: still record the view entity, but skip writing while the client is neither `active` nor `spawned`.

### Network user-message dispatch shares a static buffer, so inner messages overwrite outer data on hook re-entry

- Vanilla GoldSrc's `DispatchUserMsg` reads each network user message into one function-static `buffer` before handing it to the client DLL handler. User messages are dispatched through the GoldSrcExt hook chain; when a hook dispatches another message before calling the original, the inner message's reads overwrite the outer message's bytes, so the outer handler receives the wrong name, length, and content.
- Fix: each dispatch uses its own local buffer.

### Duplicate cvar registration by client DLLs leaks; rejected cvars keep DLL literals and crash in `Z_Free`

- Vanilla GoldSrc's `hudRegisterVariable` always allocates a new cvar struct; when a cvar with the same name exists, the client gets an unregistered copy and the struct leaks. `Cvar_RegisterVariable` rejects a name that already exists or matches a command without copying `string` into the zone; game DLL cvars hold DLL string literals in `string`, and a later `Cvar_DirectSet` calling `Z_Free` on it crashes with `Z_Free: freed a pointer without ZONEID`.
- Fix: duplicate registration returns the already registered cvar; rejected cvars still get a zone copy first.

### `R_StudioProcessGait` indexes `seqdesc` with an out-of-range gait sequence

- Vanilla GoldSrc's `R_StudioProcessGait` indexes `seqdesc` directly with `pplayer->gaitsequence` without an upper-bound check. When a client model has fewer sequences than the gait sequence number sent by the server (e.g. a custom player model), it reads `fps` / `linearmovement` / `numframes` out of bounds, and the computed `gaitframe` accumulates across frames.
- Fix: set a gait sequence beyond the sequence count to 0 before reading `seqdesc`, matching the client's `StudioProcessGait`.

### Player color remapping supports only 11 skin slots and loses masked transparency after remapping

- Vanilla GoldSrc's `MAX_REMAP_SKINS` is 11, so remapped textures from index 11 onward share the `skin_t` slot of texture 0, and the cache compares only model and colors, not texture index, binding those textures to the remapped result of texture 0; remapped textures are loaded without the masked flag, so a remappable texture with `STUDIO_NF_MASKED` loses transparency after remapping.
- Fix: support `MAX_SKINS` (32) independent remap slots and fall back to the original texture out of range; choose the alpha texture by `STUDIO_NF_MASKED` when remapping.

### `-ad` replacement textures of mismatched size are used as-is, reading out of bounds

- Vanilla GoldSrc's `Mod_AdSwap` does not check the dimensions of `img` in `ad_wad`, returning its pixels and palette directly, and `Mod_LoadTextures` uploads using the width and height of the BSP `DEFAULT` texture, reading out of bounds when sizes differ.
- Fix: replace only when `img` and `DEFAULT` have the same width and height; otherwise report and keep the original texture. Cached images and WAD directories are likewise integrity-checked.

### VGUI cursor position is converted in the wrong direction in fullscreen; `BaseUI.Paint` passes desktop coordinates in windowed mode

- Vanilla GoldSrc's `SurfaceSetCursorPos` applies the read-direction conversion again to video-mode coordinates in fullscreen before handing them to `SDL_WarpMouseInWindow`, which expects window coordinates, so the cursor lands roughly halfway off when the render resolution is lower than the desktop; `VGuiWrap2_Paint` in windowed mode passes the window's desktop coordinates as `x, y` to `IBaseUI::Paint`, so plugins offsetting by them draw outside the output.
- Fix: cursor position uses the inverse of the read-direction conversion; `BaseUI.Paint` passes `0, 0` in both modes.

### VGUI nested `pushMakeCurrent` loses the parent clip and translation on pop

- Vanilla GoldSrc's `EngineSurface::pushMakeCurrent` only saves the global scissor and does not flush the parent's unflushed text before push; `popMakeCurrent` unconditionally disables scissor, so after returning from a nested panel the parent loses its clip and the parent's text is submitted with the child's translation and clip.
- Fix: maintain a state stack; push flushes the parent text before saving translation and scissor, and pop restores the parent state.

### VGUI font cache out-of-bounds, new pages not cleared, underline width, and custom font registration defects

- Vanilla GoldSrc's `CFontTextureCache` indexes the current page with -1 when the character height is ≥128; a new page clears only a pointer-sized amount instead of whole page bytes; the cached underline glyph width disagrees with the drawn width; `AddCustomFontFile` registers by relative path on Windows and cannot unregister on shutdown, and does not actually register fonts on Linux; `VGUI2_DrawStringReverseClient` reads out of bounds before the string for empty or single-character strings; the color written by `VGUI2_Draw_CharacterAdd` leaks to later draw calls that do not reset the color.
- Fix: page types and height limits match the SDK; new pages are cleared in full before upload; underline fonts cache by the actual width; custom fonts register by local path and unregister properly; fix the out-of-bounds read and color state.

### VGUI input maps right Shift to left Shift, and keypad Enter never confirms dialogs

- Vanilla GoldSrc's modifier sync maps `KMOD_RSHIFT` to left Shift (left/right Alt, Ctrl, and Win are correctly distinguished), a typo that makes `IsKeyDown(KEY_LSHIFT)` true while holding right Shift; `m_bTranslateExtendedKeys` is written only in the constructor and setter and never read, so keypad Enter always reports `KEY_PAD_ENTER` and cannot confirm dialogs.
- Fix: both input syncs keep `KEY_RSHIFT` and send only Pressed/Released; when the switch is true, `KEY_PAD_ENTER` is translated to `KEY_ENTER`.

### GameUI pre-startup console messages replay only the first line; GameUI load path is fixed to `valve`

- Vanilla GoldSrc's pre-startup console buffer appends `\0` after every message, so startup replay prints only the first; `CBaseUI::Initialize` uses the fixed relative path `cl_dlls\GameUI.dll` / `cl_dlls/gameui.so`, so a mod-local GameUI cannot take priority; both branches of `VGuiWrap_SetVisible` set the root panel visible.
- Fix: pre-startup messages append a single terminator and replay in full; GameUI is resolved through `COM_ExpandFilename` on the search path so the mod-local copy takes priority; root panel visibility is set by `state != 0`.
