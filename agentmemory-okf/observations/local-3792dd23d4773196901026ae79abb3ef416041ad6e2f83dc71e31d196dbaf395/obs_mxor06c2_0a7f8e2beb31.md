---
type: CommandRun
title: Execute documented build script
description: Running project build and checking system state in OpenWarp
resource: agentmemory://observation/obs_mxor06c2_0a7f8e2beb31
tags: ["Rust workspace", "documented build", "CI/CD build script", "commandrun"]
timestamp: 2026-12-15T13:39:33.266626+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 5
confidence: 1
---
# Summary

The system initiated a documented build process for the OpenWarp project. It verified disk space and git cleanliness before executing the main build script, compiling numerous Rust crates including several internal workspace members.

## Facts
- Command runs in ~/Work/OpenWarp
- Performs disk space check before build
- Checks git status for cleanliness (allowing skills-lock)
- Sets WARP_SKIP_COMMON_SKILLS_INSTALL=1 to skip certain installs
- Executes ./script/run --dont-open
- Build involves multiple local crates: firebase, lsp, websocket, warp, sum_tree, local_control, natural_language_detection, app-installation-detection, asset_macro

## Concepts
- Rust workspace
- documented build
- CI/CD build script

## Files
- `~/Work/OpenWarp/script/run`
- `~/Work/OpenWarp/app`
- `~/Work/OpenWarp/crates/firebase`
- `~/Work/OpenWarp/crates/lsp`
- `~/Work/OpenWarp/crates/websocket`
- `~/Work/OpenWarp/crates/sum_tree`
- `~/Work/OpenWarp/crates/local_control`
- `~/Work/OpenWarp/crates/natural_language_detection`
- `~/Work/OpenWarp/crates/app-installation-detection`
- `~/Work/OpenWarp/crates/asset_macro`

_Importance: 5 · Confidence: 1_
