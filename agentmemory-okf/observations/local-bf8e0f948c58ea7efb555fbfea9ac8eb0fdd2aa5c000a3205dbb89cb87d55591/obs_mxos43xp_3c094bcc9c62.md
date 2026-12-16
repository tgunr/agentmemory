---
type: CommandRun
title: Check WarpOss version
description: Running binary version command in terminal
resource: agentmemory://observation/obs_mxos43xp_3c094bcc9c62
tags: ["binary version check", "macOS app bundle", "debug build", "commandrun"]
timestamp: 2026-12-15T14:10:36.397871+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 3
confidence: 1
---
# Summary

The user attempted to verify the version of the WarpOss binary within the ~/Work/OpenWarp directory. The command returned 'Oz <unknown>', indicating the version string might not be explicitly set or recognized in the current debug build.

## Facts
- Command executed: ./target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss --version
- Output: Oz <unknown>
- Exit code: 0

## Concepts
- binary version check
- macOS app bundle
- debug build

## Files
- `~/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss`

_Importance: 3 · Confidence: 1_
