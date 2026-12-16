---
type: CommandRun
title: Inspect entrypoint script
description: Reading script/run to understand project build/run logic
resource: agentmemory://observation/obs_mxos1c2y_4c8b3701cdcf
tags: ["cross-platform entrypoint", "bash scripting", "cargo run", "OSS vs internal builds", "commandrun"]
timestamp: 2026-12-15T14:08:26.986346+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 4
confidence: 1
---
# Summary

The user examined the first 60 lines of `script/run` to understand how the project handles cross-platform execution. The script centralizes environment setup, such as feature flags and channel detection, before delegating to platform-specific logic.

## Facts
- The script `script/run` is a cross-platform entrypoint for Warp builds.
- On macOS, it delegates to `./script/macos/run` for `.app` bundle management.
- On Linux/Windows, it invokes `cargo run` directly.
- It manages internal vs OSS build detection via `warp-channel-config` presence.
- It handles environment variable mapping for features and channel configuration.

## Concepts
- cross-platform entrypoint
- bash scripting
- cargo run
- OSS vs internal builds

## Files
- `script/run`

_Importance: 4 · Confidence: 1_
