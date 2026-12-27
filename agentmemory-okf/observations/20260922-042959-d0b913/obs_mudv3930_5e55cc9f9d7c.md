---
type: FileRead
title: Read cross-platform Warp build entrypoint script
description: First 60 of 162 lines of bash entrypoint for local Warp builds
resource: agentmemory://observation/obs_mudv3930_5e55cc9f9d7c
tags: ["bash build script", "cross-platform build entrypoint", "cargo run", "Warp channel config", "fileread"]
timestamp: 2026-09-23T08:49:20.311607+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Read the first 60 lines of /Users/davec/Work/openwarp/script/run, a cross-platform bash entrypoint for running a local Warp build. It handles channel config installation, internal vs OSS build detection via warp-channel-config presence, and shared argument parsing before delegating to platform-specific scripts or cargo run. The file was truncated, so lines 61-162 remain unread.

## Facts
- Path: /Users/davec/Work/openwarp/script/run
- File is 162 lines, 5169 bytes, bash with set -e
- Output truncated at line 60; hint says use offset=61 to continue
- Defaults: FEATURES="gui", INSTALL_COMMON_SKILLS=1, FORCE_COMMON_SKILLS=0
- Runs ./script/install_channel_config before platform-specific execution
- Detects warp-channel-config on PATH to set WARP_BIN_NAME (warp/local vs warp-oss/oss) and WARP_CHANNEL
- Argument parsing supports --features, --, MAC_ARGS, CARGO_PARAMS, WARP_ARGS

## Concepts
- bash build script
- cross-platform build entrypoint
- cargo run
- Warp channel config

## Files
- `/Users/davec/Work/openwarp/script/run`

_Importance: 3 · Confidence: 1_
