---
type: CommandRun
title: Listed OpenWarp MacOS binary directory contents
description: Terminal listing of OpenWarp.app MacOS folder
resource: agentmemory://observation/obs_mug0gqyf_68b6acc08e10
tags: ["macOS application bundle structure", "OpenWarp binary", "warp-oss executable", "commandrun"]
timestamp: 2026-09-24T20:55:20.437173+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 3
confidence: 1
---
# Summary

The terminal command listed the MacOS binary directory inside the OpenWarp application bundle, revealing the warp-oss executable. The binary is approximately 338MB with standard executable permissions and is owned by user davec. This confirms the main OpenWarp application binary is present on the system.

## Facts
- Command executed: ls -la /Applications/OpenWarp.app/Contents/MacOS/
- Single executable found: warp-oss (338150688 bytes)
- warp-oss permissions: -rwxr-xr-x, owner davec, group admin, dated Sep 23 05:40
- Exit code 0, no errors reported

## Concepts
- macOS application bundle structure
- OpenWarp binary
- warp-oss executable

## Files
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`

_Importance: 3 · Confidence: 1_
