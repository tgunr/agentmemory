---
type: FileRead
title: Read build log for WarpOss bundling
description: Analysis of build.log from the kanban workspace
resource: agentmemory://observation/obs_mxosxsfj_e47dc7b2b8e7
tags: ["Rust compilation warnings", "macOS app bundling", "hdiutil deprecation", "linker eh_frame error", "Git SSH access error", "fileread"]
timestamp: 2026-12-15T14:33:41.167839+00:00
source: agentmemory
session_id: local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026
importance: 3
confidence: 1
---
# Summary

The build log shows a successful bundling of the WarpOss application despite a failed attempt to fetch internal channel configurations via SSH. It also contains several technical warnings regarding linker limits, deprecated hdiutil commands, and future Rust incompatibilities.

## Facts
- Build failed to access ssh://git@github.com/warpdotdev/warp-channel-config.git, skipping internal channel config installation.
- Linker warning: ld: __eh_frame section too large (max 16MB).
- Rust warning: 'block' crate v0.1.6 contains code that will be rejected by future Rust versions.
- Successful bundling of WarpOss.app and WarpOss.dmg completed in 14.942s.
- Output paths: /Users/davec/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app and /Users/davec/Work/OpenWarp/target/debug/bundle/dmg/WarpOss.dmg

## Concepts
- Rust compilation warnings
- macOS app bundling
- hdiutil deprecation
- linker eh_frame error
- Git SSH access error

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_86c71b3d/build.log`

_Importance: 3 · Confidence: 1_
