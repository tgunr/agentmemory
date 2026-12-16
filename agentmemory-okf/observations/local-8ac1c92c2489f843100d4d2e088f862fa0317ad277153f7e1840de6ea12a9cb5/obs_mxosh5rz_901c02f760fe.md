---
type: CommandRun
title: Inspect process resource usage and open files
description: Running ps and lsof on PID 12366
resource: agentmemory://observation/obs_mxosh5rz_901c02f760fe
tags: ["process monitoring", "resource usage", "lsof", "memory footprint", "commandrun"]
timestamp: 2026-12-15T14:20:45.311810+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command to monitor the memory footprint and open file descriptors of the WarpOss process. This provides insight into the application's resource consumption and loaded assets, specifically showing heavy usage of system font files.

## Facts
- Target PID: 12366
- Process: /Users/davec/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss
- RSS memory usage: 483824 KB
- Process has been running for 00:39
- Open files include various system fonts in /Library/Fonts/

## Concepts
- process monitoring
- resource usage
- lsof
- memory footprint

## Files
- `/Users/davec/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss`

_Importance: 3 · Confidence: 1_
