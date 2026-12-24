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

### Client entity and model components have out-of-bounds reads and writes

- Vanilla GoldSrc's client entity, model, and temporary-entity index handling lacks bounds checks, so malformed indices can cause out-of-bounds reads and writes or terminate the client.
- Fix: model, entity, and attachment indices are range-checked consistently, returning null/default or skipping the effect on out-of-range input; related network messages are checked only after all fields are read so skipping cannot desync the message stream.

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

### Model and event precache components have out-of-bounds reads and writes

- Vanilla GoldSrc's model and event precache lookups can read or write out of bounds when a table is full, causing crashes or wrong results.
- Fix: both lookup loops bound by the table capacity and stop early on an empty slot.

### `va` component has data corruption and out-of-bounds writes

- Vanilla GoldSrc's `va` result-slot layout is wrong, so consecutive calls overwrite each other, and non-Windows platforms also write out of bounds.
- Fix: 16 independent 1024-byte slots keep 16 consecutive call results intact; all platforms use bounded formatting and append a terminator when truncated.

### `COM_NormalizeAngles` leaves angles beyond one turn outside ±180 after normalizing

- Vanilla GoldSrc's `COM_NormalizeAngles` first does `fmod(angle, 360)` and then subtracts or adds 360 according to the original sign, so 721 becomes -359 and 360 becomes -360, still outside ±180. The function normalizes usercmd view angles uploaded by the client, entity angles, event arguments, and demo playback view angles.
- Fix: `fmod` first, then add or subtract 360 based on the `fmod` result, so the result is always in [-180, 180].

### Message bit-stream component has data corruption and out-of-bounds reads and writes

- Vanilla GoldSrc's message bit stream writes bit coordinates, cross-word fields, and bit angles with data errors and undefined behavior, and reads bit strings and angles with out-of-bounds access.
- Fix: correct bit-coordinate precision, cross-word write position, and bit-angle computation; add error handling and capacity limits to bit-string reads; return 0 on a read error for angles.

### `SZ_Print` component has out-of-bounds reads and writes

- Vanilla GoldSrc's `SZ_Print` reads and writes out of bounds on an empty buffer or on overflow.
- Fix: an empty buffer is treated as a new string, and nothing is copied on overflow.

### File path and base name handling component has buffer overflows

- Vanilla GoldSrc's file path, base name, and directory argument handling lack length checks and can overflow buffers.
- Fix: copy bounded by the destination capacity with a terminator, rejecting or skipping overly long names.

### TGA and BMP asset parser components have buffer overflows, out-of-bounds reads and writes, and data corruption

- Vanilla GoldSrc's TGA, BMP, and VGUI BMP parsing lacks bounds checks on malformed files, causing buffer overflows, out-of-bounds reads and writes, and data corruption.
- Fix: parse by the actual fields and validate all lengths, dimensions, and palette ranges, rejecting malformed files and freeing allocated buffers; VGUI BMP locates pixels by the actual offset and aligns rows to 4 bytes.

### More than 1000 entries in `titles.txt` crashes the client

- Vanilla GoldSrc's `TextMessageParse` calls `Sys_Error` when there are more than 1000 messages, so an oversized `titles.txt` terminates the client.
- Fix: print a warning and keep the first 1000 parsed entries.

### RCON failure recording is broken and never bans under default settings; passwords are logged in plain text

- Vanilla GoldSrc's `SV_AddFailedRcon` only stops on an empty slot, skipping a matching address and writing a new slot counted from 0 on every failure, so `sv_rcon_minfailures` is never reached under default settings and brute-force attempts are never banned. The `rcon` log also writes the whole command including the plain-text password to the console and server log, and a correct password with no command never reaches the `Empty rcon` branch.
- Fix: reuse and accumulate the existing record for the same address, compare the failure threshold correctly and truncate records when the limit is lowered; replace the password in the log with `***`; reply `Empty rcon` when the password is correct but no command is given.

### `logaddress_add` crashes when adding a second address, and `logaddress_del` loses all log addresses when deleting the head

- Vanilla GoldSrc's log-address list has defects: `logaddress_add` crashes when adding a second distinct address and does not compare the tail node so a duplicate address is logged twice; `logaddress_del` loses and leaks all remaining addresses when deleting the head; a successful `logaddress_del` still prints `Couldn't find address in list`.
- Fix: traverse and compare every node, keep the remaining nodes when deleting the head, and do not print the error after a successful deletion.

### Voice data is written without reserving space, and overflow drops all unreliable messages for that client in the frame

- Vanilla GoldSrc's `SV_ParseVoiceData` writes into the target datagram without checking remaining space; the client datagram allows overflow, and `SZ_GetSpace` clears the whole buffer on overflow, after which `SV_SendClientDatagram` discards all unreliable messages accumulated for that client in the frame.
- Fix: check the remaining datagram space (including reserved bytes) before writing and skip only this voice packet when it is insufficient.

### mapcycle over 8191 characters disconnects the client

- Vanilla GoldSrc's `SV_SendServerinfo` truncates a mapcycle over 8191 characters to 8191 characters, while the client's `MSG_ReadString` returns after reading 8191 characters without reading the terminating 0, so the client treats the trailing 0 as message type `svc_bad` and disconnects.
- Fix: truncate to 8190 characters so the terminator falls within the read limit.

### NetChannel fragment reassembly component has out-of-bounds reads and writes, UAF, and data corruption

- Vanilla GoldSrc's NetChannel fragment reassembly has out-of-bounds reads and writes, UAF, and data corruption, and out-of-order fragments may be lost, leaked, or misordered.
- Fix: drop the stream after overflow, insert fragments ordered by index, decompress only on successful assembly, clean up resources properly on file open failure, and check capacity before assembly.

### File fragment download component has data corruption and crashes

- Vanilla GoldSrc's `.ztmp` file fragments mishandle transmission length, original size, and decompression results, possibly writing corrupted files or crashing on failure.
- Fix: track transmission length and original size separately, check allocation and decompression results, and free buffers and write nothing on failure.

### Small files compute the first fragment length wrong; compressed copies and empty mapcycle leak

- Vanilla GoldSrc's `Netchan_CreateFileFragments` and `Netchan_CreateFileFragmentsFromBuffer` take `MIN(remaining, chunksize)` and then subtract the file header length, so a file shorter than the header has a negative first fragment length and a file shorter than `chunksize` is split into two fragments; `Netchan_CreateFileFragmentsFromBuffer` copies the compressed data into fragments and never frees the compressed buffer, leaking one per custom spray; `SV_SendServerinfo` frees the mapcycle buffer only when it is non-empty, leaking 1 byte per signon for an empty file.
- Fix: compute the first fragment as `chunksize - header length` so files that fit become one fragment; refuse to send when the header is longer than `chunksize`; free the compressed buffer after sending and free an empty mapcycle too.

### The file system allows `..` paths outside the search path; `fallback_dir` can mount arbitrary directories

- Vanilla GoldSrc and the SDK concatenate names onto search paths verbatim, so `../x` can read and write files outside the search path; `fallback_dir` is not validated, and a remote server can also send a directory name to clients via `svc_sendextrainfo` to mount arbitrary directories.
- Fix: after merging `.` and `dir/..`, reject any path that still starts with `..`, has a root name, or has a drive letter; `fallback_dir` accepts only a single plain directory name and prints a notice and skips otherwise.

### StuffText filtering can be bypassed with tabs, quotes, semicolons, etc.; command separators in server names inject commands

- Vanilla GoldSrc's `ValidStuffText` treats only space, `;`, and newline as command boundaries, checks only the first match for each forbidden command, and matches with a literal trailing space, so `echo hi;\tquit`, `echo hi;"quit"`, `echo hi;alias x quit`, etc. can run restricted commands; `S2C_REDIRECT` and `CL_Retry_f` also do not check for `;` or newlines when concatenating the server name into `connect` / `listen`, so a server name can inject extra commands.
- Fix: check command boundaries, quotes, and matches at any position using the actual command buffer splitting and tokenizing rules; disconnect or refuse `retry` when a server name contains a separator.

### Server command execution component has UAF

- Vanilla GoldSrc's `pfnServerExecute` runs map-change/shutdown commands synchronously while called from the game DLL, so later code can access freed or wrong entities.
- Fix: stop at map-change or shutdown commands, leaving them and later commands for the frame-start command buffer execution.

### Server view setup component has data corruption and crashes

- Vanilla GoldSrc's `PF_setview_I` writes to the message buffer while the client channel is not initialized, causing data corruption and crashes.
- Fix: still record the view entity, but skip writing while the client is not ready.

### Network user-message dispatch shares a static buffer, so inner messages overwrite outer data on hook re-entry

- Vanilla GoldSrc's `DispatchUserMsg` reads each network user message into one function-static `buffer` before handing it to the client DLL handler. User messages are dispatched through the GoldSrcExt hook chain; when a hook dispatches another message before calling the original, the inner message's reads overwrite the outer message's bytes, so the outer handler receives the wrong name, length, and content.
- Fix: each dispatch uses its own local buffer.

### cvar registration component has data corruption and crashes

- Vanilla GoldSrc's `hudRegisterVariable` and `Cvar_RegisterVariable` leak memory or corrupt memory on duplicate or rejected registrations, which can crash.
- Fix: duplicate registration returns the already registered cvar; rejected cvars still get a safe copy first.

### Studio component has out-of-bounds reads and writes

- Vanilla GoldSrc's `R_StudioProcessGait` uses an out-of-range index to read sequence descriptions.
- Fix: set a gait sequence beyond the sequence count to 0 before reading.

### Player color remapping supports only 11 skin slots and loses masked transparency after remapping

- Vanilla GoldSrc's `MAX_REMAP_SKINS` is 11, so remapped textures from index 11 onward share the `skin_t` slot of texture 0, and the cache compares only model and colors, not texture index, binding those textures to the remapped result of texture 0; remapped textures are loaded without the masked flag, so a remappable texture with `STUDIO_NF_MASKED` loses transparency after remapping.
- Fix: support `MAX_SKINS` (32) independent remap slots and fall back to the original texture out of range; choose the alpha texture by `STUDIO_NF_MASKED` when remapping.

### Replacement texture component has out-of-bounds reads and writes

- Vanilla GoldSrc's `-ad` replacement textures of mismatched size are used at the original texture size, causing out-of-bounds reads and writes.
- Fix: replace only when sizes match; otherwise report and keep the original texture. Cached images and WAD directories are likewise integrity-checked.

### VGUI cursor position is converted in the wrong direction in fullscreen; `BaseUI.Paint` passes desktop coordinates in windowed mode

- Vanilla GoldSrc's `SurfaceSetCursorPos` applies the read-direction conversion again to video-mode coordinates in fullscreen before handing them to `SDL_WarpMouseInWindow`, which expects window coordinates, so the cursor lands roughly halfway off when the render resolution is lower than the desktop; `VGuiWrap2_Paint` in windowed mode passes the window's desktop coordinates as `x, y` to `IBaseUI::Paint`, so plugins offsetting by them draw outside the output.
- Fix: cursor position uses the inverse of the read-direction conversion; `BaseUI.Paint` passes `0, 0` in both modes.

### VGUI nested `pushMakeCurrent` loses the parent clip and translation on pop

- Vanilla GoldSrc's `EngineSurface::pushMakeCurrent` only saves the global scissor and does not flush the parent's unflushed text before push; `popMakeCurrent` unconditionally disables scissor, so after returning from a nested panel the parent loses its clip and the parent's text is submitted with the child's translation and clip.
- Fix: maintain a state stack; push flushes the parent text before saving translation and scissor, and pop restores the parent state.

### VGUI font component has out-of-bounds reads and writes and data corruption

- Vanilla GoldSrc's VGUI font cache, string drawing, and custom font registration have out-of-bounds reads and writes and data corruption, and some fonts fail to display or unregister correctly.
- Fix: align page types and height limits, clear new pages in full before upload, fix width calculation, out-of-bounds reads, and font registration order.

### VGUI input maps right Shift to left Shift, and keypad Enter never confirms dialogs

- Vanilla GoldSrc's modifier sync maps `KMOD_RSHIFT` to left Shift (left/right Alt, Ctrl, and Win are correctly distinguished), a typo that makes `IsKeyDown(KEY_LSHIFT)` true while holding right Shift; `m_bTranslateExtendedKeys` is written only in the constructor and setter and never read, so keypad Enter always reports `KEY_PAD_ENTER` and cannot confirm dialogs.
- Fix: both input syncs keep `KEY_RSHIFT` and send only Pressed/Released; when the switch is true, `KEY_PAD_ENTER` is translated to `KEY_ENTER`.

### GameUI pre-startup console messages replay only the first line; GameUI load path is fixed to `valve`

- Vanilla GoldSrc's pre-startup console buffer appends `\0` after every message, so startup replay prints only the first; `CBaseUI::Initialize` uses the fixed relative path `cl_dlls\GameUI.dll` / `cl_dlls/gameui.so`, so a mod-local GameUI cannot take priority; both branches of `VGuiWrap_SetVisible` set the root panel visible.
- Fix: pre-startup messages append a single terminator and replay in full; GameUI is resolved through `COM_ExpandFilename` on the search path so the mod-local copy takes priority; root panel visibility is set by `state != 0`.

### Server moving-entity list component has a buffer overflow

- Vanilla GoldSrc's `SV_AddLinksToPM_` lacks a capacity check before writing the entity list, causing a buffer overflow.
- Fix: check capacity before writing, skip the entry on overflow, and keep other lists updated normally.

### Demo management commands have out-of-bounds reads and writes and data corruption

- Vanilla GoldSrc's demo management commands have defects: `removedemo`'s file name suffix check is wrong so segment removal always fails; `swapdemo` does not check the second segment index, which can corrupt the startup segment or read/write out of bounds; `setdemoinfo` does not check the segment index upper bound, which can read/write out of bounds.
- Fix: fix the suffix check and validate all segment index bounds, rejecting execution on out-of-range or invalid arguments.

### Client prediction error smoothing component has a data error

- Vanilla GoldSrc's `CL_CheckPredictionError` writes the server position into the slot indexed by packet number instead of the acknowledged command slot, repeatedly triggering error smoothing and corrupting unrelated command slots when the server sends packets faster than commands.
- Fix: write back to the acknowledged command slot that was just compared, avoiding repeated errors and slot pollution.

### First clientdata sends back all-zero prediction data

- Vanilla GoldSrc's `last_command_ack` static variable is not initialized to -1, so the first clientdata of the first connection in a process also sends prediction data back, pouring the zero values (view angles, velocity, ammo, etc.) from prediction slots into this frame's clientdata.
- Fix: skip prediction data transfer on the first clientdata.

### Studio collision cache component has data corruption

- Vanilla GoldSrc's Studio hull cache shares a pool across entries and clears all entries on overflow, and its cache key omits the shield-skip flag and game-DLL entity state, so it can return wrong collision results.
- Fix: each cache entry keeps its own collision data, the missing state is included in the cache key, and the cache is bypassed when the state cannot be determined.

### Studio bounding box component has out-of-bounds reads and writes, double free, and computation errors

- Vanilla GoldSrc's Studio bounding box calculation has vertex counting errors, misses negative half-range points, double-frees the buffer when the file header is invalid, and reads sequence-group animation data out of bounds.
- Fix: fix vertex counting and negative half-range points, release the buffer only once on a unified cleanup path, and read animation data from the validated sequence-group file.

### Missing Sven Co-op external sequence group crashes

- Vanilla Sven Co-op reads animation data from a null pointer when both external sequence-group paths have no file, causing a crash.
- Fix: return an all-zero still animation table when both paths are missing, leaving the model in a still pose.

### `COM_Parse` and `COM_ParseLine` components have out-of-bounds reads and writes and data corruption

- Vanilla GoldSrc's command parsing functions have out-of-bounds reads and writes on unclosed quotes, overly long tokens, and empty lines, and misclassify high bytes as line endings, splitting commands.
- Fix: stop at the terminator on an unclosed quote, limit token length, read unsigned bytes, and handle empty data correctly.

### KeyValues parser component has out-of-bounds reads and writes and data corruption

- Vanilla GoldSrc's KeyValues parser has data corruption and out-of-bounds reads and writes when overwriting existing values, handling braces inside quotes, and reading comments/strings.
- Fix: free the old value correctly on overwrite, distinguish quoted braces, and fix the read cursor and high-byte handling.

### Savegame component has out-of-bounds reads and writes and data corruption

- Vanilla GoldSrc's savegame read/write lacks validation, causing out-of-bounds reads and writes and data corruption with malformed or corrupted save files, and failed restores may still wrongly activate the server.
- Fix: validate negative values, size overflows, token table and entity table ranges, and clear level memory and end loading when a restore fails.

### Demo playback component logic defect

- Vanilla GoldSrc still executes `reconnect` and `retry` during demo playback, reopening the loading screen or reconnecting to the server it was recorded from.
- Fix: ignore `reconnect` and `retry` during playback.

### System clock component monotonicity defect

- Vanilla GoldSrc uses a non-monotonic clock on POSIX, so system time adjustments make the game clock jump.
- Fix: read system time from a monotonic clock.

### Host time handling component has data corruption and logic errors

- Vanilla GoldSrc's `Host_FilterTime` does not validate non-finite or negative time arguments, which can corrupt the global time base; fixed frame time is also not limited by the maximum frame time and does not sync the old time, causing a time spike when switching back to normal mode.
- Fix: check time arguments for finite positive values, and apply the maximum frame time limit and old-time sync to fixed frames as well.

### Keys are not released when the window loses focus

- Vanilla GoldSrc only disables the mouse when the window loses focus and does not release held keys, so the player keeps moving after switching to the background until focus returns.
- Fix: clear input state and release all keys when focus is lost.

### MP3 fade component defect

- Vanilla GoldSrc's MP3 fade resets the deadline and jumps back to full volume on repeated requests, and modifies device volume per frame using the main-thread clock; `mp3 stop` cuts playback immediately.
- Fix: fade advances by output frames, repeated requests do not reset it, and the stop command fades out.

### `CM_CalcPAS` component has out-of-bounds reads and writes

- Vanilla GoldSrc's `CM_CalcPAS` statistics loop reads out of bounds for certain leaf counts.
- Fix: iterate only over valid leaf bits.

### GameUI dialog component behavior defects

- Vanilla GoldSrc's GameUI has several behavior defects: changing settings on multiple pages queues multiple restart requests that run nested; the property dialog widens only to one side and becomes off-center; the Tooltip window can be covered by later dialogs and measures wrong on first hover; the Advanced page wrongly enables Apply as soon as it opens.
- Fix: merge restart requests and defer them until after all pages apply, widen the property dialog symmetrically within the work area, bring the Tooltip to front and re-layout on each show, and fix the Advanced page modification notification.
