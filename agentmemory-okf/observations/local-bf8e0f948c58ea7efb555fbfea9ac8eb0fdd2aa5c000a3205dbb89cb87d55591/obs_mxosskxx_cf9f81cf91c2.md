---
type: CommandRun
title: Smoke test TUI binaries and version
description: Running version check and listing debug binaries
resource: agentmemory://observation/obs_mxosskxx_cf9f81cf91c2
tags: ["smoke test", "binary verification", "TUI", "commandrun"]
timestamp: 2026-12-15T14:29:38.181647+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 3
confidence: 1
---
# Summary

The agent executed a smoke test to verify the version output of the WarpOss binary and to confirm the existence of various TUI-related debug binaries in the build directory. This establishes the current state of the compiled artifacts.

## Facts
- WarpOss version output is "Oz <unknown>"
- Presence of warp-tui, warp-tui-dev, and warp-tui-oss binaries in target/debug/
- warp-tui binaries are approximately 857MB

## Concepts
- smoke test
- binary verification
- TUI

## Files
- `~/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss`
- `~/Work/OpenWarp/target/debug/warp-tui`
- `~/Work/OpenWarp/target/debug/warp-tui-dev`
- `~/Work/OpenWarp/target/debug/warp-tui-oss`

_Importance: 3 · Confidence: 1_
