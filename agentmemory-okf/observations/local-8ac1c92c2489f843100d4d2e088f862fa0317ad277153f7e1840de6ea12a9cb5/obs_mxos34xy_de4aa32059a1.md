---
type: FileRead
title: Read macOS run script
description: Inspecting script/macos/run to understand application launch process
resource: agentmemory://observation/obs_mxos34xy_de4aa32059a1
tags: ["macOS app bundling", "bash scripting", "cargo metadata", "environment variable orchestration", "fileread"]
timestamp: 2026-12-15T14:09:51.046965+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 4
confidence: 1
---
# Summary

The user inspected the macOS-specific launch script to understand how the application is bundled and executed. This reveals the dependency on specific environment variables and the use of cargo bundles for macOS integration.

## Facts
- The script is a macOS-specific implementation of `./script/run`.
- It runs Warp as a real .app bundle to support custom URL schemes and user notifications.
- Requires WARP_BIN_NAME, WARP_CHANNEL, and FEATURES environment variables.
- Dynamically resolves the cargo target directory using `cargo metadata` and `jq`.
- Supports both 'local' and 'oss' channels, mapping them to WarpLocal.app or WarpOss.app.

## Concepts
- macOS app bundling
- bash scripting
- cargo metadata
- environment variable orchestration

## Files
- `script/macos/run`

_Importance: 4 · Confidence: 1_
