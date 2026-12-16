---
type: CommandRun
title: Search path configuration in warp_core
description: Investigating directory path logic and environment overrides
resource: agentmemory://observation/obs_mxosrcuh_88d27accfd2f
tags: ["path resolution", "directory management", "Rust dirs crate", "commandrun"]
timestamp: 2026-12-15T14:28:41.033714+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 4
confidence: 1
---
# Summary

The agent searched `crates/warp_core/src/paths.rs` to understand how the application determines its home, state, and TUI configuration directories. This is part of an investigation into path resolution and potential environment variable overrides.

## Facts
- grep results show heavy reliance on `dirs::home_dir()` for path construction.
- `state_dir()`, `secure_state_dir()`, and `tui_state_dir()` are defined in `crates/warp_core/src/paths.rs`.
- `tui_state_dir()` defaults to `secure_state_dir()` or `state_dir()` joined with "tui".
- Search for `env::var` in `crates/warp_core/src/paths.rs` returned no immediate matches in the provided head output.

## Concepts
- path resolution
- directory management
- Rust dirs crate

## Files
- `crates/warp_core/src/paths.rs`

_Importance: 4 · Confidence: 1_
