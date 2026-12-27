---
type: FileRead
title: macOS bundle script release-channel and architecture configuration
description: script/macos/bundle lines 408-462
resource: agentmemory://observation/obs_mudvu67z_745daa11e2ba
tags: ["release channel configuration", "macOS app bundling", "target architecture selection", "fileread"]
timestamp: 2026-09-23T09:10:16.316120+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

The script configures bundle identifiers, app names, URL schemes, and feature flags per release channel, then determines output paths based on explicit or auto-detected architecture. This portion establishes channel-specific build behavior before later bundling steps.

## Facts
- Dev channel sets WARP_BIN=dev, BUNDLE_ID=dev.warp.Warp-Dev, WARP_APP_NAME=WarpDev, WARP_SCHEME_NAME=warpdev, and enables warp_control_cli.
- Dev channel exports FRAMEWORK_OVERRIDE=dev and HANDLE_MARKDOWN=1.
- Preview channel sets WARP_BIN=preview, BUNDLE_ID=dev.warp.Warp-Preview, WARP_APP_NAME=WarpPreview, WARP_SCHEME_NAME=warppreview, and enables preview_channel, jemalloc_pprof, and heap_usage_tracking.
- Stable channel sets WARP_BIN=stable, BUNDLE_ID=dev.warp.Warp-Stable, WARP_APP_NAME=Warp, WARP_SCHEME_NAME=warp, and enables jemalloc_pprof and heap_usage_tracking.
- OSS channel sets WARP_BIN=warp-oss, BUNDLE_ID=dev.warp.WarpOss, WARP_APP_NAME=WarpOss, WARP_SCHEME_NAME=warposs, and uses FEATURES=release_bundle,extern_plist.
- Output directory defaults to target/$TARGET_PROFILE_DIR/bundle/osx.
- Specific TARGET_ARCH handling sets DEFAULT_TARGET and BUNDLE_DIR under target/$INTEL_TARGET or target/$ARM_TARGET.
- Auto-detection chooses Intel or ARM defaults and sets ADDITIONAL_TARGET when default is Intel.

## Concepts
- release channel configuration
- macOS app bundling
- target architecture selection

## Files
- `/Users/davec/Work/openwarp/script/macos/bundle`

_Importance: 4 · Confidence: 1_
