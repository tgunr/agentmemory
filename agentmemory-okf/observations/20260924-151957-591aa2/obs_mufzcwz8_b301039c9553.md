---
type: discovery
title: OpenWarp binary location and version
description: /Applications/openwarp is a symlink to OpenWarp.app's warp-oss binary
resource: agentmemory://observation/obs_mufzcwz8_b301039c9553
tags: ["OpenWarp", "macOS app bundle", "warp-oss binary", "discovery"]
timestamp: 2026-09-24T20:24:22.001257+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 2
confidence: 1
---
# Summary

The openwarp command resolves to a symlink pointing at the OpenWarp.app bundle's warp-oss executable. Its --version flag reports "Oz <unknown>", suggesting a development/unversioned build.

## Facts
- /Applications/openwarp is a symlink to /Applications/OpenWarp.app/Contents/MacOS/warp-oss
- Running --version returns "Oz <unknown>"
- Owner is davec, admin group

## Concepts
- OpenWarp
- macOS app bundle
- warp-oss binary

## Files
- `/Applications/openwarp`
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`

_Importance: 2 · Confidence: 1_
