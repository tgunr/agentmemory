---
type: CommandRun
title: Launch and verify WarpOss.app
description: Starting the debug bundle and checking running processes
resource: agentmemory://observation/obs_mxosgi5j_e48231488d12
tags: ["macOS app bundling", "process management", "terminal-server", "commandrun"]
timestamp: 2026-12-15T14:20:14.695612+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 4
confidence: 1
---
# Summary

The user launched the debug build of the WarpOss macOS application and used ps to confirm the application and its terminal-server process are active. This verifies the application successfully bootstraps in the debug environment.

## Facts
- Launched ~/work/OpenWarp/target/debug/bundle/osx/WarpOss.app
- Verified execution of warp-oss terminal-server with parent PID 12366
- Process /Users/davec/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss is running

## Concepts
- macOS app bundling
- process management
- terminal-server

## Files
- `~/work/OpenWarp/target/debug/bundle/osx/WarpOss.app`

_Importance: 4 · Confidence: 1_
