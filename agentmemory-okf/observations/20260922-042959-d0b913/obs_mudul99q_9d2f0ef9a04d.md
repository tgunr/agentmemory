---
type: Search
title: Bundle ID and app name mappings for Warp build configurations
description: grep on script/macos/bundle in /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_mudul99q_9d2f0ef9a04d
tags: ["macOS bundle identifier", "build configuration", "Warp app", "search"]
timestamp: 2026-09-23T08:35:20.746842+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Searched script/macos/bundle for BUNDLE_ID and WARP_APP_NAME definitions across Warp build variants. Found five configurations (Local, Dev, Preview, Stable, Oss) with their respective bundle identifiers and app display names, spanning lines 392-433. This maps each build flavor to its macOS bundle identity.

## Facts
- Line 392: BUNDLE_ID="dev.warp.Warp-Local", line 393: WARP_APP_NAME="WarpLocal"
- Line 402: BUNDLE_ID="dev.warp.Warp-Dev", line 403: WARP_APP_NAME="WarpDev"
- Line 417: BUNDLE_ID="dev.warp.Warp-Preview", line 418: WARP_APP_NAME="WarpPreview"
- Line 425: BUNDLE_ID="dev.warp.Warp-Stable", line 426: WARP_APP_NAME="Warp"
- Line 432: BUNDLE_ID="dev.warp.WarpOss", line 433: WARP_APP_NAME="WarpOss"
- Command exit code was 0 (success)

## Concepts
- macOS bundle identifier
- build configuration
- Warp app

## Files
- `script/macos/bundle`

_Importance: 4 · Confidence: 1_
