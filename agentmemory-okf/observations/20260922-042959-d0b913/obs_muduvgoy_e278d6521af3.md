---
type: CommandRun
title: Check git remotes and inspect upstream Cargo.toml for app identifier
description: /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_muduvgoy_e278d6521af3
tags: ["git remotes", "Cargo.toml", "bundle identifier", "openwarp", "Rust workspace", "commandrun"]
timestamp: 2026-09-23T08:43:16.929432+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command in /Users/davec/Work/openwarp to list git remotes and inspect app/Cargo.toml from the upstream/main branch. It confirmed origin points to a personal fork (tgunr/warp) while upstream tracks warpdotdev/warp. The Cargo.toml reveals bundle identifier "dev.zap.Zap" and app name "Zap" at lines 841-842, suggesting the project references Zap branding/identifiers alongside warp crates.

## Facts
- Working directory: /Users/davec/Work/openwarp
- Git remote origin: git@github.com:tgunr/warp.git (fetch and push)
- Git remote upstream: https://github.com/warpdotdev/warp (fetch and push)
- Upstream main app/Cargo.toml crate names: warp, zap-oss, generate_settings_schema
- Line 841: identifier = "dev.zap.Zap"
- Line 842: name = "Zap"

## Concepts
- git remotes
- Cargo.toml
- bundle identifier
- openwarp
- Rust workspace

## Files
- `/Users/davec/Work/openwarp/app/Cargo.toml`

_Importance: 3 · Confidence: 1_
