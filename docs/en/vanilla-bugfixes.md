# Vanilla GoldSrc Bug Fixes

This document records each bug in vanilla GoldSrc that HLND2T has fixed.

### On a server, player models jitter wildly at their network-predicted interpolated positions while riding trains or moving platforms

- In vanilla GoldSrc, the drawn pose of platform entities and their riders, the `cl_vsmoothing`-smoothed camera, and other players interpolated by `ex_interp` follow different clocks, so they jump relative to each other on every snapshot; when spectating a player on a platform in first person, the observer does not move with the platform and the camera jitters relative to the carriage.
- Fix: platforms, riders, and the camera are drawn at one shared pose before `cl_vsmoothing`, other players are interpolated in platform-local coordinates, and an observer's view uses the drawn position of the observed player on the platform.
