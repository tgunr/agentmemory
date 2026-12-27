---
type: CommandRun
title: grep of cargo build flags in script/run
description: openwarp repository, script/run build script inspection
resource: agentmemory://observation/obs_muduxmpk_b7f40fcd8cc7
tags: ["cargo build", "--features", "--profile", "--bin", "script/run", "commandrun"]
timestamp: 2026-09-23T08:44:58.036847+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Inspected the openwarp build script script/run to understand how cargo build flags are handled. The script maps legacy --features entries, handles --profile via case statements, and invokes cargo run with --bin, --features, and additional cargo parameters. This reveals the build configuration mechanism for internal vs OSS variants.

## Facts
- Command ran: grep for cargo build, --bin, --features, --profile in script/run
- Line 10: comment about detecting internal vs OSS builds and mapping legacy --features entries
- Line 52: --features case statement entry
- Line 79: --profile case statement entry
- Line 126: intercepts --features entries by warp-channel-config
- Lines 153-157: cargo run --bin "$WARP_BIN_NAME" --features "$FEATURES" with CARGO_PARAMS and WARP_ARGS
- Variables used: WARP_BIN_NAME, FEATURES, CARGO_PARAMS, WARP_ARGS
- Exit code: 0

## Concepts
- cargo build
- --features
- --profile
- --bin
- script/run

## Files
- `/Users/davec/Work/openwarp/script/run`

_Importance: 5 · Confidence: 1_
