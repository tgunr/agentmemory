---
type: CommandRun
title: Inspect existing macOS application bundles
description: Checking build artifacts and disk space in OpenWarp project
resource: agentmemory://observation/obs_mun0gk4c_5d240f3fc13c
tags: ["macOS application bundles", ".app bundles", "build artifacts", "commandrun"]
timestamp: 2026-09-29T18:29:34.807133+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 3
confidence: 1
---
# Summary

The user inspected the build directory to identify existing macOS application bundles and their locations. This helps determine the current state of build artifacts and ensures sufficient disk space for new builds.

## Facts
- Existing .app bundles found in target/debug/bundle/osx/ and target/debug/bundle/dmg/
- Bundles include: WarpLocal.app, WarpOss.app, and Zap.app
- Free disk space on /System/Volumes/Data is 15Gi

## Concepts
- macOS application bundles
- .app bundles
- build artifacts

## Files
- `target/debug/bundle/osx/WarpLocal.app`
- `target/debug/bundle/osx/WarpOss.app`
- `target/debug/bundle/osx/Zap.app`
- `target/debug/bundle/dmg/WarpLocal.app`
- `target/debug/bundle/dmg/WarpOss.app`
- `target/debug/bundle/dmg/Zap.app`

_Importance: 3 · Confidence: 1_
