---
type: FileRead
title: Read lines 100-159 of OpenWarp script/run bash launcher
description: /Users/davec/Work/openwarp/script/run
resource: agentmemory://observation/obs_mudvt1el_6d73142915fb
tags: ["bash script", "cargo features", "environment variables", "OS detection", "OpenWarp", "script/run", "fileread"]
timestamp: 2026-09-23T09:09:23.418692+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

Read the middle section of the OpenWarp script/run launcher, revealing common skills installation logic, deprecated cargo feature intercepts mapped to env vars, and OS-specific execution paths (macOS vs Linux). This is routine inspection of build/run orchestration code.

## Facts
- File is a 162-line bash script; lines 100-159 were read (offset=100, limit=60)
- Common skills installation is gated by INSTALL_COMMON_SKILLS, WARP_SKIP_COMMON_SKILLS_INSTALL, and FORCE_COMMON_SKILLS env vars
- Deprecated cargo features are mapped to environment variables: with_local_server→WITH_LOCAL_SERVER, with_local_session_sharing_server→WITH_LOCAL_SESSION_SHARING_SERVER, with_sandbox_telemetry→WITH_SANDBOX_TELEMETRY
- On Darwin, exec delegates to ./script/macos/run with MAC_ARGS and WARP_ARGS
- On Linux/MINGW/MSYS, runs cargo run --bin $WARP_BIN_NAME --features $FEATURES with CARGO_PARAMS and WARP_ARGS
- FEATURES and WARP_CHANNEL are exported before OS branching

## Concepts
- bash script
- cargo features
- environment variables
- OS detection
- OpenWarp
- script/run

## Files
- `/Users/davec/Work/openwarp/script/run`

_Importance: 2 · Confidence: 1_
