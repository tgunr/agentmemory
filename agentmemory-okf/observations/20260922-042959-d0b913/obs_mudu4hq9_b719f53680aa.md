---
type: CommandRun
title: Inspect release channel configuration in macOS bundle script
description: Ran in /Users/davec/Work/openwarp; viewed lines 380-440 of script/macos/bundle
resource: agentmemory://observation/obs_mudu4hq9_b719f53680aa
tags: ["macOS bundle script", "release channel configuration", "Cargo features", "build configuration", "commandrun"]
timestamp: 2026-09-23T08:22:18.557841+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

The agent inspected lines 380-440 of script/macos/bundle to understand how the macOS build script configures per-release-channel settings. The output reveals that each channel (local, dev, preview, stable, oss) sets distinct values for WARP_BIN, BUNDLE_ID, WARP_APP_NAME, WARP_SCHEME_NAME, and Cargo features, with dev and oss having special handling for framework overrides and Sentry. This matters because it defines how different build variants are produced and what features are enabled for each.

## Facts
- script/macos/bundle lines 380-440 contain an if/elif chain on $RELEASE_CHANNEL
- Channels handled: local, dev, preview, stable, oss
- local: WARP_BIN=warp, BUNDLE_ID=dev.warp.Warp-Local, WARP_APP_NAME=WarpLocal, WARP_SCHEME_NAME=warplocal, adds agent_mode_debug, sets FRAMEWORK_OVERRIDE=dev
- dev: WARP_BIN=dev, BUNDLE_ID=dev.warp.Warp-Dev, WARP_APP_NAME=WarpDev, WARP_SCHEME_NAME=warpdev, adds agent_mode_debug, jemalloc_pprof, heap_usage_tracking, warp_control_cli, sets FRAMEWORK_OVERRIDE=dev and HANDLE_MARKDOWN=1
- preview: WARP_BIN=preview, BUNDLE_ID=dev.warp.Warp-Preview, WARP_APP_NAME=WarpPreview, WARP_SCHEME_NAME=warppreview, adds preview_channel, jemalloc_pprof, heap_usage_tracking
- stable: WARP_BIN=stable, BUNDLE_ID=dev.warp.Warp-Stable, WARP_APP_NAME=Warp, WARP_SCHEME_NAME=warp, adds jemalloc_pprof, heap_usage_tracking
- oss: WARP_BIN=warp-oss, BUNDLE_ID=dev.warp.WarpOss, WARP_APP_NAME=WarpOss, WARP_SCHEME_NAME=warposs, uses release_bundle,extern_plist, drops cocoa_sentry because OSS does not ship Sentry
- CARGO_PROFILE defaults to release-lto unless dev, in which case TARGET_PROFILE_DIR=debug; OUT_DIR=target/$TARGET_PROFILE_DIR/bundle/osx

## Concepts
- macOS bundle script
- release channel configuration
- Cargo features
- build configuration

## Files
- `script/macos/bundle`

_Importance: 5 · Confidence: 1_
