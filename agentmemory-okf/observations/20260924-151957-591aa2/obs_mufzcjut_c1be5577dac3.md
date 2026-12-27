---
type: CommandRun
title: List Warp.app bundle directory
description: Verified Warp.app exists as macOS app bundle
resource: agentmemory://observation/obs_mufzcjut_c1be5577dac3
tags: ["macOS app bundle", "Warp terminal", "commandrun"]
timestamp: 2026-09-24T20:24:04.994150+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 1
confidence: 1
---
# Summary

Ran ls -la on /Applications/Warp.app to inspect its top-level structure. Confirmed it is a standard macOS application bundle with a Contents directory. No further action taken.

## Facts
- Path /Applications/Warp.app exists and is a directory
- Bundle contains a Contents subdirectory (standard macOS app bundle layout)
- Owned by user davec, group staff

## Concepts
- macOS app bundle
- Warp terminal

## Files
- `/Applications/Warp.app`

_Importance: 1 · Confidence: 1_
