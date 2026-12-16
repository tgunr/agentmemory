---
type: CommandRun
title: Build warp-oss with GUI features
description: Running cargo build for the OpenWarp project
resource: agentmemory://observation/obs_mxoscz33_f2637e1d1e89
tags: ["cargo build", "Rust linker warning", "dwarf unwind offsets", "future incompatibility report", "commandrun"]
timestamp: 2026-12-15T14:17:30.015316+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 4
confidence: 1
---
# Summary

The user executed a cargo build for the warp-oss binary with GUI features enabled. The build succeeded, but triggered a linker warning regarding large unwind offsets and a future compatibility warning for the 'block' crate.

## Facts
- Command: cargo build --bin warp-oss --features gui
- Build completed successfully in 4m 51s
- Linker warning: __eh_frame section too large (max 16MB)
- Warning: 'block' crate v0.1.6 will be rejected by future Rust versions

## Concepts
- cargo build
- Rust linker warning
- dwarf unwind offsets
- future incompatibility report

## Files
- `~/work/OpenWarp/app`
- `~/work/OpenWarp/crates/warp_terminal`
- `~/work/OpenWarp/crates/ai`
- `~/work/OpenWarp/crates/cloud_object_models`
- `~/work/OpenWarp/crates/onboarding`
- `~/work/OpenWarp/crates/mcp`
- `~/work/OpenWarp/crates/cloud_object_client`

_Importance: 4 · Confidence: 1_
