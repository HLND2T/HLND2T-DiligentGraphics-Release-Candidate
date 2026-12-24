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
