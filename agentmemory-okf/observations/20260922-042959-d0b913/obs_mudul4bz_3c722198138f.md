---
type: CommandRun
title: Grep for "openwarp" returns no matches in two Rust files
description: Searched app/src/features.rs and crates/warp_core/src/channel/state.rs
resource: agentmemory://observation/obs_mudul4bz_3c722198138f
tags: ["grep code search", "Rust source files", "commandrun"]
timestamp: 2026-09-23T08:35:14.347656+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

A recursive grep for the literal string "openwarp" was run against two Rust source files in the openwarp repository. The command produced no output, meaning the term does not appear in app/src/features.rs or crates/warp_core/src/channel/state.rs. This indicates the project name is not self-referenced in those feature flag or channel state modules.

## Facts
- Command executed from /Users/davec/Work/openwarp
- Searched for string "openwarp" recursively in app/src/features.rs and crates/warp_core/src/channel/state.rs
- Output was empty; no matches found
- Exit code 0

## Concepts
- grep code search
- Rust source files

## Files
- `app/src/features.rs`
- `crates/warp_core/src/channel/state.rs`

_Importance: 2 · Confidence: 1_
