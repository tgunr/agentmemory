---
type: CommandRun
title: Inspect warp-oss processes and artifacts
description: Checking running instances, build artifacts, and logs
resource: agentmemory://observation/obs_mxosvrt5_2f332de39e3b
tags: ["process monitoring", "debug builds", "macOS app bundling", "commandrun"]
timestamp: 2026-12-15T14:32:07.049608+00:00
source: agentmemory
session_id: local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command to identify active warp-oss processes, verify the existence of debug build bundles, and locate the application logs. This is likely part of a debugging or process monitoring workflow for the OpenWarp project.

## Facts
- Two warp-oss processes are running (PIDs 12366 and 12412) with uptimes of ~12m and ~11m.
- WarpOss.app is located in ~/Work/OpenWarp/target/debug/bundle/osx/.
- Logs are stored at /Users/davec/Library/Logs/warp-oss.log.
- The build directory also contains WarpLocal.app and Zap.app.

## Concepts
- process monitoring
- debug builds
- macOS app bundling

## Files
- `~/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app`
- `~/Library/Logs/warp-oss.log`

_Importance: 3 · Confidence: 1_
