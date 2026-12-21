---
type: CommandRun
title: Inspected OpenWarp Cargo workspace members and built binaries
description: Ran terminal command to view workspace definition and locate built warp binaries
resource: agentmemory://observation/obs_mun0e7jc_ed696792dc1b
tags: ["Cargo workspace", "Rust project structure", "commandrun"]
timestamp: 2026-09-29T18:27:45.188219+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 4
confidence: 1
---
# Summary

The agent inspected the OpenWarp workspace configuration and confirmed which crates are part of the default build set, then located a built debug binary at target/debug/warp with no macOS app bundles present.

## Facts
- Cargo.toml workspace members are "crates/*" and "app"
- default-members excludes serve-wasm and integration; includes app plus crates/channel_versions, command, editor, graphql, markdown_parser, sum_tree, warpui, warp_completer, warp_terminal, warp_util
- A built executable exists at target/debug/warp
- No .app bundles were found under target

## Concepts
- Cargo workspace
- Rust project structure

## Files
- `~/Desktop/OpenWarp/Cargo.toml`
- `~/Desktop/OpenWarp/target/debug/warp`

_Importance: 4 · Confidence: 1_
