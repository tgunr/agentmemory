---
type: FileRead
title: Examine Warp configuration path logic
description: Reading crates/warp_core/src/paths.rs
resource: agentmemory://observation/obs_mxosrgla_0c3487e7d07f
tags: ["path resolution", "configuration management", "Rust", "ChannelState", "fileread"]
timestamp: 2026-12-15T14:28:45.886304+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The user inspected the implementation of path resolution logic in `warp_core`. This reveals how the application isolates configuration files across different release channels and data profiles using home-relative directories.

## Facts
- Warp uses a `.warp` directory for config by default (WARP_CONFIG_DIR).
- The directory name varies based on ChannelState: Stable/Preview use `.warp`, while Oss, Dev, Integration, and Local use suffixes (e.g., `.warp-oss`).
- `warp_home_config_dir_name` appends an optional `data_profile` to the base directory name.
- Paths are computed relative to the user's home directory using `dirs::home_dir()`.

## Concepts
- path resolution
- configuration management
- Rust
- ChannelState

## Files
- `crates/warp_core/src/paths.rs`

_Importance: 5 · Confidence: 1_
