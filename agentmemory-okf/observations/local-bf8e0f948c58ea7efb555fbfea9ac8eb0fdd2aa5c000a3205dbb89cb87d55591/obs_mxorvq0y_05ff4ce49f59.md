---
type: FileRead
title: Examine run scripts
description: Reading macOS-specific and top-level run scripts
resource: agentmemory://observation/obs_mxorvq0y_05ff4ce49f59
tags: ["bash scripting", "macOS app bundling", "cargo metadata", "environment variable orchestration", "fileread"]
timestamp: 2026-12-15T14:04:05.122452+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 4
confidence: 1
---
# Summary

The user examined the entry point scripts for running the project. The inspection reveals that the project uses a wrapper script to handle platform-specific execution, particularly for macOS app bundling and environment configuration.

## Facts
- The script `script/macos/run` is a macOS-specific implementation of `./script/run`.
- It runs Warp as a real .app bundle to support custom URL schemes and notifications.
- Expected environment variables: `WARP_BIN_NAME`, `WARP_CHANNEL`, and `FEATURES`.
- It dynamically resolves the Cargo target directory using `cargo metadata`.
- Determines app path based on channel (local vs oss) and build profile (debug vs release).

## Concepts
- bash scripting
- macOS app bundling
- cargo metadata
- environment variable orchestration

## Files
- `script/macos/run`
- `script/run`

_Importance: 4 · Confidence: 1_
