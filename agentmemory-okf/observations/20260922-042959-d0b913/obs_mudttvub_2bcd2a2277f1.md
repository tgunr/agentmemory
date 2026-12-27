---
type: CommandRun
title: Root Cargo.toml is workspace-only; cargo-bundle v0.11.0 installed
description: openwarp project build tooling inspection
resource: agentmemory://observation/obs_mudttvub_2bcd2a2277f1
tags: ["Cargo workspace", "cargo-bundle", "Rust binary build", "script/run launcher", "commandrun"]
timestamp: 2026-09-23T08:14:03.631171+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

The terminal inspection confirmed the OpenWarp root uses a workspace Cargo.toml without a package crate. cargo-bundle v0.11.0 is installed, but script/run launches the binary via cargo run --bin with feature flags rather than cargo bundle or cargo build directly.

## Facts
- Root Cargo.toml line 1 contains [workspace], with no [package] section present
- cargo-bundle v0.11.0 is installed and available
- script/run lines 153-157 invoke cargo run --bin "$WARP_BIN_NAME" --features "$FEATURES" with cargo params
- No cargo bundle or cargo build invocations found in script/run

## Concepts
- Cargo workspace
- cargo-bundle
- Rust binary build
- script/run launcher

## Files
- `Cargo.toml`
- `script/run`

_Importance: 4 · Confidence: 1_
