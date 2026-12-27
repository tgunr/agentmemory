---
type: CommandRun
title: Inspect app/Cargo.toml binary definitions at HEAD
description: Ran git grep on Cargo.toml in /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_muduziyt_28329129e775
tags: ["Cargo.toml binary targets", "Rust workspace configuration", "commandrun"]
timestamp: 2026-09-23T08:46:26.497395+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to inspect binary crate definitions in app/Cargo.toml at the HEAD commit. The output reveals five binary targets: warp-oss, warp, integration, stable, and dev, with the package name "warp". This was a read-only inspection with no errors.

## Facts
- Working directory: /Users/davec/Work/openwarp
- Inspected file: app/Cargo.toml at HEAD commit
- Package name: warp (lines 7 and 13)
- Binary crates defined: warp-oss, warp, integration, stable, dev
- Exit code: 0

## Concepts
- Cargo.toml binary targets
- Rust workspace configuration

## Files
- `/Users/davec/Work/openwarp/app/Cargo.toml`

_Importance: 3 · Confidence: 1_
