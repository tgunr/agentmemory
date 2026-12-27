---
type: CommandRun
title: Read macOS bundle script release channel logic
description: Lines 410-470 of script/macos/bundle in openwarp repo
resource: agentmemory://observation/obs_mudu969e_c04f0d3e0242
tags: ["macOS app bundling", "release channel configuration", "shell script build logic", "architecture targeting Intel ARM", "commandrun"]
timestamp: 2026-09-23T08:25:56.973079+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Read a section of the macOS bundle build script showing how release channels configure build variables and features. The dev/preview/stable/oss branches set binary names, bundle IDs, app names, scheme names, and Cargo features. The script also handles Intel vs ARM architecture targeting for build output directories.

## Facts
- Command: sed -n '410,470p' script/macos/bundle in /Users/davec/Work/openwarp
- Script handles release channels: dev, preview, stable, oss
- Dev channel exports FRAMEWORK_OVERRIDE="dev" and HANDLE_MARKDOWN=1
- Preview/stable channels enable jemalloc_pprof and heap_usage_tracking features
- OSS channel drops cocoa_sentry feature; uses features release_bundle,extern_plist
- Each channel sets WARP_BIN, BUNDLE_ID, WARP_APP_NAME, WARP_SCHEME_NAME
- Architecture targeting supports INTEL_ARCH and ARM_ARCH with DEFAULT_TARGET and BUNDLE_DIR
- OUT_DIR and DOCK_TILE_PLUGIN_DIR are defined for bundle output paths

## Concepts
- macOS app bundling
- release channel configuration
- shell script build logic
- architecture targeting Intel ARM

## Files
- `script/macos/bundle`

_Importance: 4 · Confidence: 1_
