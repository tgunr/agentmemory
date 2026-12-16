---
type: CommandRun
title: Explore project structure and build artifacts
description: Investigating target directory size and Metal shader usage
resource: agentmemory://observation/obs_mxoq7tba_65d3b23f2d9c
tags: ["Rust build artifacts", "Metal shaders", "macOS app bundling", "build.rs", "commandrun"]
timestamp: 2026-12-15T13:17:30.022406+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 3
confidence: 1
---
# Summary

The user executed a reconnaissance command to understand the project's build footprint and shader implementation. The output reveals a massive debug build directory and identifies where Metal/shader-related build logic resides within the workspace.

## Facts
- The `target/debug` directory is extremely large (106GB).
- Existing macOS bundles found: `target/debug/bundle/osx/WarpLocal.app` and `target/debug/bundle/osx/Zap.app`.
- Metal usage detected in `script/macos/install_build_deps` and `crates/warpui/build.rs`.
- Project contains numerous crates, including `warpui`, `warpui_core`, and `warp_assets`.

## Concepts
- Rust build artifacts
- Metal shaders
- macOS app bundling
- build.rs

## Files
- `~/Work/OpenWarp/target/debug`
- `crates/warpui/build.rs`
- `script/macos/install_build_deps`

_Importance: 3 · Confidence: 1_
