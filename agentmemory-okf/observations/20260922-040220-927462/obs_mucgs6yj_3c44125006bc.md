---
type: CommandRun
title: Checked OpenWarp macOS executable exists
description: Verified the warp-oss binary in the OpenWarp app bundle.
resource: agentmemory://observation/obs_mucgs6yj_3c44125006bc
tags: ["macOS app bundle", "binary presence check", "commandrun"]
timestamp: 2026-09-22T09:21:03.544072+00:00
source: agentmemory
session_id: 20260922_040220_927462
importance: 1
confidence: 1
---
# Summary

The terminal check confirmed that the OpenWarp application bundle contains a large executable named warp-oss at the expected macOS path. This verifies the binary is present and executable, which may be useful for further inspection or execution checks.

## Facts
- Command used: ls -l /Applications/OpenWarp.app/Contents/MacOS/warp-oss 2>/dev/null || true
- Output showed an executable file at /Applications/OpenWarp.app/Contents/MacOS/warp-oss
- File size is 338150688 bytes, owned by davec with group admin
- File timestamp is May 18 13:59
- Command exited with code 0 and no error output

## Concepts
- macOS app bundle
- binary presence check

## Files
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`

_Importance: 1 · Confidence: 1_
