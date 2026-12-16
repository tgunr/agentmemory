---
type: CommandRun
title: Inspect build artifacts and running processes
description: Listing debug bundles and checking for active OpenWarp processes
resource: agentmemory://observation/obs_mxos1baa_0dc14522f2b6
tags: ["Rust debug builds", "macOS app bundles", "process monitoring", "commandrun"]
timestamp: 2026-12-15T14:08:25.954724+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 3
confidence: 1
---
# Summary

The user inspected the target directory to locate compiled application bundles and verified the current process tree. This confirms that WarpOss.app and its terminal-server are active in the debug environment.

## Facts
- Debug bundles exist in target/debug/bundle/dmg and target/debug/bundle/osx
- WarpOss.app is currently running (PID 86139)
- A terminal-server process is running as part of WarpOss.app (PID 86147)
- Available bundles include WarpLocal, WarpOss, and Zap

## Concepts
- Rust debug builds
- macOS app bundles
- process monitoring

## Files
- `~/work/OpenWarp/target/debug/bundle/dmg/WarpOss.app`
- `~/work/OpenWarp/target/debug/bundle/osx/WarpOss.app`

_Importance: 3 · Confidence: 1_
