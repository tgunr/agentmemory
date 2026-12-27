---
type: CommandRun
title: Create symlink to OpenWarp binary
description: ln -sf to expose warp-oss executable as openwarp
resource: agentmemory://observation/obs_mufzcub9_a0170865bcfc
tags: ["symlink", "macOS app bundle", "CLI accessibility", "commandrun"]
timestamp: 2026-09-24T20:24:18.546639+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 4
confidence: 1
---
# Summary

A symlink was created at /Applications/openwarp pointing to the OpenWarp.app bundle's warp-oss macOS executable, making the app binary invocable directly from /Applications/openwarp. The operation succeeded with no errors.

## Facts
- Created symbolic link at /Applications/openwarp
- Symlink target is /Applications/OpenWarp.app/Contents/MacOS/warp-oss
- Command used -sf flags (force, symbolic)
- Exit code 0, no errors

## Concepts
- symlink
- macOS app bundle
- CLI accessibility

## Files
- `/Applications/openwarp`
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`

_Importance: 4 · Confidence: 1_
