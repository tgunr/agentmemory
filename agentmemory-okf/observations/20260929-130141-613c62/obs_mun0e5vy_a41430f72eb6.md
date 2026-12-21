---
type: CommandRun
title: Explored app/ directory and Cargo.toml binary crate definitions
description: cd ~/Desktop/OpenWarp; ls app; grep Cargo.toml package/bin entries
resource: agentmemory://observation/obs_mun0e5vy_a41430f72eb6
tags: ["Rust Cargo.toml", "binary crate configuration", "commandrun"]
timestamp: 2026-09-29T18:27:43.051377+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to list the app/ directory and extract package/bin definitions from app/Cargo.toml. The warp project defines one library crate and four binary crates with separate entry points. This establishes the crate structure of the OpenWarp desktop application.

## Facts
- Project root is ~/Desktop/OpenWarp
- app/ contains assets, build.rs, Cargo.toml, channels, DockTilePlugin, examples, resources, src, tests
- Cargo.toml package name is "warp"
- Library crate "warp" at src/lib.rs
- Binary crates: warp-oss (src/bin/oss.rs), warp (src/bin/local.rs), integration (src/bin/integration.rs), stable (src/bin/stable.rs)

## Concepts
- Rust Cargo.toml
- binary crate configuration

## Files
- `~/Desktop/OpenWarp/app/Cargo.toml`

_Importance: 4 · Confidence: 1_
