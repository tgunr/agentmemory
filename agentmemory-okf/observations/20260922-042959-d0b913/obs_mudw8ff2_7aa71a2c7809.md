---
type: FileRead
title: macOS bundle script cargo profile and release channel configuration
description: Reading lines 355-414 of bundle script (1102 total lines)
resource: agentmemory://observation/obs_mudw8ff2_7aa71a2c7809
tags: ["shell script", "cargo profile", "macOS app bundle", "release channel configuration", "build configuration", "fileread"]
timestamp: 2026-09-23T09:21:21.417629+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

The observation shows a macOS bundle build script that selects Rust cargo profiles and configures app bundle identifiers based on DEBUG and RELEASE_CHANNEL environment variables. It differentiates local and dev release channels, assigning distinct bundle IDs, app names, scheme names, Cargo features, and framework overrides for each build type.

## Facts
- File path: /Users/davec/Work/openwarp/script/macos/bundle
- Shell script infers CARGO_PROFILE from DEBUG and RELEASE_CHANNEL variables; dev profile maps to TARGET_PROFILE_DIR=debug
- Cargo profile variants include release-tui, release-cli, release-lto, with debug_assertions variants for tui/cli/lto artifacts
- RELEASE_CHANNEL=local sets WARP_BIN=warp, BUNDLE_ID=dev.warp.Warp-Local, WARP_APP_NAME=WarpLocal, WARP_SCHEME_NAME=warplocal, FRAMEWORK_OVERRIDE=dev, adds agent_mode_debug feature
- RELEASE_CHANNEL=dev sets WARP_BIN=dev, BUNDLE_ID=dev.warp.Warp-Dev, WARP_APP_NAME=WarpDev, WARP_SCHEME_NAME=warpdev, FRAMEWORK_OVERRIDE=dev, HANDLE_MARKDOWN=1, and features agent_mode_debug, jemalloc_pprof, heap_usage_tracking, warp_control_cli
- Output truncated at line 414; hint indicates continuation at offset=415

## Concepts
- shell script
- cargo profile
- macOS app bundle
- release channel configuration
- build configuration

## Files
- `/Users/davec/Work/openwarp/script/macos/bundle`

_Importance: 4 · Confidence: 1_
