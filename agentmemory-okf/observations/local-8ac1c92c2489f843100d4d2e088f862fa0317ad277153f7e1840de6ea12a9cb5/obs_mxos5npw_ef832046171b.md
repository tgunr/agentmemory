---
type: CommandRun
title: Search build and run commands in AGENTS.md
description: Investigating project execution scripts and environment variables
resource: agentmemory://observation/obs_mxos5npw_ef832046171b
tags: ["CLI development", "TUI (Terminal User Interface)", "Environment variables", "Rust cargo", "CI/CD workflows", "commandrun"]
timestamp: 2026-12-15T14:11:48.692977+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 4
confidence: 1
---
# Summary

The agent searched AGENTS.md to identify the correct commands for building, running, and formatting the project. This provides the necessary workflow for local development, including TUI/GUI modes and environment configuration for local servers.

## Facts
- GUI desktop app can be run via `cargo run` or `./script/run`
- Headless TUI front-end runs via `./script/run-tui` (located in `crates/warp_tui`)
- Local server connection requires `WITH_LOCAL_SERVER=1`
- Environment variables `SERVER_ROOT_URL` and `WS_SERVER_URL` control network endpoints
- Formatting tools include `run-clang-format.py` and `wgslfmt`
- Bootstrap script `./script/bootstrap` handles agent skill installation

## Concepts
- CLI development
- TUI (Terminal User Interface)
- Environment variables
- Rust cargo
- CI/CD workflows

## Files
- `~/work/OpenWarp/AGENTS.md`
- `~/work/OpenWarp/script/run`
- `~/work/OpenWarp/script/run-tui`

_Importance: 4 · Confidence: 1_
