---
type: CommandRun
title: Inspected macOS bundle script lines 355-410
description: Viewed cargo profile and release channel logic via terminal sed
resource: agentmemory://observation/obs_mudu8ful_2bf8ccbe5f48
tags: ["macOS app bundling", "cargo profile inference", "release channel configuration", "shell script conditional logic", "build feature flags", "commandrun"]
timestamp: 2026-09-23T08:25:22.745482+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Read a section of the macOS bundle shell script to understand how cargo profiles and build identities are selected. The logic branches on debug mode, release channel (local/dev/stable), and artifact type (tui/cli/warpctrl), setting bundle identifiers, app names, feature flags, and framework overrides accordingly. This matters for understanding how different Warp build variants are produced on macOS.

## Facts
- Script/macos/bundle lines 355-410 define cargo profile inference based on DEBUG, RELEASE_CHANNEL, and ARTIFACT variables
- Profile variants include dev, release-tui, release-cli, release-lto, with _debug_assertions suffixes for non-local dev channels
- Release channel "local" sets WARP_BIN="warp", BUNDLE_ID="dev.warp.Warp-Local", WARP_APP_NAME="WarpLocal", exports FRAMEWORK_OVERRIDE="dev"
- Release channel "dev" sets WARP_BIN="dev", BUNDLE_ID="dev.warp.Warp-Dev", WARP_APP_NAME="WarpDev", adds features agent_mode_debug, jemalloc_pprof, heap_usage_tracking, warp_control_cli
- TARGET_PROFILE_DIR defaults to CARGO_PROFILE but becomes "debug" when CARGO_PROFILE is "dev"
- Command ran in /Users/davec/Work/openwarp with 14.83s duration, kernel reused

## Concepts
- macOS app bundling
- cargo profile inference
- release channel configuration
- shell script conditional logic
- build feature flags

## Files
- `script/macos/bundle`

_Importance: 4 · Confidence: 1_
