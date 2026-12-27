---
type: Search
title: Cargo.toml profile definitions enumerated
description: Search for profile sections in openwarp Cargo.toml
resource: agentmemory://observation/obs_mudvvo2q_a31da10cae5b
tags: ["Cargo profiles", "release builds", "profile inheritance", "search"]
timestamp: 2026-09-23T09:11:26.111355+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

Inspected Cargo.toml to enumerate all build profiles, including inheritance chains and shorthand aliases used for release, CLI, TUI, WASM, and dev variants.

## Facts
- File: /Users/davec/Work/openwarp/Cargo.toml
- 28 matches found across profile sections
- Base profiles: release (425), dev (437), dev.package (448)
- release-lto (482) with shorthand rlto (490); release-lto-debug_assertions (494) with shorthand rltoda (502)
- release-cli (509) inherits release-lto; release-cli-debug_assertions (519); shorthands rcli (523), rclida (526)
- release-tui (531) inherits release-cli; release-tui-debug-assertions (536)
- release-wasm (540); release-wasm-debug_assertions (546)
- dev-remote (552); dev-wasm (556)

## Concepts
- Cargo profiles
- release builds
- profile inheritance

## Files
- `/Users/davec/Work/openwarp/Cargo.toml`

_Importance: 2 · Confidence: 1_
