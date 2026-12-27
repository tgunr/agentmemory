---
type: CommandRun
title: Inspected macOS bundle channel mapping and openwarp refs
description: Ran sed and grep against script/macos/bundle in openwarp repo
resource: agentmemory://observation/obs_mudu7hfc_85afad523fd9
tags: ["macOS bundle build script", "release channel configuration", "cargo profile inference", "bundle identifier mapping", "commandrun"]
timestamp: 2026-09-23T08:24:38.134194+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Inspected the macOS bundle build script to understand how release channels map to cargo profiles, bundle identifiers, app names, and feature flags. Also searched for any 'openwarp' references across config files, finding none. This reveals the multi-channel build configuration used for Warp's macOS distribution.

## Facts
- Channel mapping in script/macos/bundle lines 360-450 infers CARGO_PROFILE from DEBUG and RELEASE_CHANNEL
- Release channels: local, dev, preview, stable, oss each set WARP_BIN, BUNDLE_ID, WARP_APP_NAME, WARP_SCHEME_NAME, FEATURES
- Bundle IDs: dev.warp.Warp-Local, dev.warp.Warp-Dev, dev.warp.Warp-Preview, dev.warp.Warp-Stable, dev.warp.WarpOss
- App names: WarpLocal, WarpDev, WarpPreview, Warp, WarpOss
- TARGET_PROFILE_DIR maps dev to debug, others to CARGO_PROFILE name
- Grep for 'openwarp' in .toml/.sh/.json/.plist excluding target/ returned no matches
- Working directory: /Users/davec/Work/openwarp

## Concepts
- macOS bundle build script
- release channel configuration
- cargo profile inference
- bundle identifier mapping

## Files
- `/Users/davec/Work/openwarp/script/macos/bundle`

_Importance: 5 · Confidence: 1_
