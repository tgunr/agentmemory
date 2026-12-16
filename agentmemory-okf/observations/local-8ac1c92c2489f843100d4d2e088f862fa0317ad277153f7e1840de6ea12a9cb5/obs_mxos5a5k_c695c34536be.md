---
type: CommandRun
title: Search for Cargo binary targets
description: Inspecting app/Cargo.toml for bin definitions
resource: agentmemory://observation/obs_mxos5a5k_c695c34536be
tags: ["Cargo binary targets", "Rust workspace", "Cargo.toml", "commandrun"]
timestamp: 2026-12-15T14:11:31.112306+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 3
confidence: 1
---
# Summary

The user ran a grep command to identify the binary definitions within the project's Cargo files. This reveals the entry points for various versions and tools within the OpenWarp repository.

## Facts
- app/Cargo.toml defines several [[bin]] targets
- warp-oss binary is located at src/bin/oss.rs
- Other binaries include: warp (src/bin/local.rs), integration (src/bin/integration.rs), stable (src/bin/stable.rs), dev (src/bin/dev.rs), and preview (src/bin/preview.rs)
- The preview binary requires the 'preview_channel' feature

## Concepts
- Cargo binary targets
- Rust workspace
- Cargo.toml

## Files
- `app/Cargo.toml`
- `src/bin/oss.rs`
- `src/bin/local.rs`
- `src/bin/integration.rs`
- `src/bin/stable.rs`
- `src/bin/dev.rs`
- `src/bin/preview.rs`

_Importance: 3 · Confidence: 1_
