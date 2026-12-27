---
type: CommandRun
title: Inspected macOS bundle script for OpenWarp release channel config
description: grep on script/macos/bundle revealed WARP_BIN, BUNDLE_ID, WARP_APP_NAME mappings and cargo check invocation
resource: agentmemory://observation/obs_mudu44hf_a168ff8f6928
tags: ["macOS app bundle configuration", "release channel variants", "cargo check build pipeline", "commandrun"]
timestamp: 2026-09-23T08:22:01.394011+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Searched the macOS bundling script for OpenWarp identifiers to understand how release channels are configured. Found distinct WARP_BIN, BUNDLE_ID, and WARP_APP_NAME values for local, dev, preview, stable, and oss channels, plus TUI-specific binary naming and cargo check invocation patterns using profiles and feature gates.

## Facts
- File: script/macos/bundle
- WARP_BIN values by channel: local=warp, dev=dev, preview=preview, stable=stable, oss=warp-oss
- BUNDLE_ID values: dev.warp.Warp-Local, dev.warp.Warp-Dev, dev.warp.Warp-Preview, dev.warp.Warp-Stable, dev.warp.WarpOss
- WARP_APP_NAME values: WarpLocal, WarpDev, WarpPreview, Warp, WarpOss
- TUI channels: local uses warp-tui, oss uses warp-tui-oss, others use warp-tui-$RELEASE_CHANNEL
- cargo check commands target $WARP_BIN with $CARGO_PROFILE and feature flags $WARP_TUI_FEATURES / $FEATURES

## Concepts
- macOS app bundle configuration
- release channel variants
- cargo check build pipeline

## Files
- `script/macos/bundle`

_Importance: 5 · Confidence: 1_
