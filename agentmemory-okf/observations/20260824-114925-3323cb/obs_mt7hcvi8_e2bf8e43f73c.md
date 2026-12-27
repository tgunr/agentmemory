---
type: CommandRun
title: cua-driver and hermes health checks pass on macOS
description: Ran cua-driver doctor and hermes computer-use doctor via zsh process PID 95660
resource: agentmemory://observation/obs_mt7hcvi8_e2bf8e43f73c
tags: ["cua-driver doctor", "hermes computer-use doctor", "macOS TCC permissions", "AX accessibility", "MCP session health", "commandrun"]
timestamp: 2026-08-24T16:58:35.260923+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

Executed a shell process that ran cua-driver doctor and hermes computer-use doctor diagnostics. Both tools report healthy status: cua-driver 0.21.0 is correctly installed and resolved, all TCC permissions are granted, the MCP session is active, and bundle identity is verified on macOS 27.0 arm64. The only non-blocking item is that Direct ScreenCaptureKit readiness was not probed because the health report is read-only.

## Facts
- cua-driver version 0.21.0 (aarch64-macos) installed at /Applications/CuaDriver.app/Contents/MacOS/cua-driver
- Home dir: /Users/davec/.cua-driver (0 release dirs cached)
- hermes computer-use doctor reports all checks OK on macOS 27.0 arm64
- Bundle identity com.trycua.driver verified; TCC Accessibility and Screen Recording granted; AX trusted and reachable
- MCP session is active; telemetry enabled via default install-id
- ScreenCaptureKit readiness not probed (read-only health report); can be granted via cua-driver permissions grant

## Concepts
- cua-driver doctor
- hermes computer-use doctor
- macOS TCC permissions
- AX accessibility
- MCP session health

## Files
- `/Applications/CuaDriver.app/Contents/MacOS/cua-driver`
- `/Users/davec/.local/bin/cua-driver`
- `/Users/davec/.cua-driver`

_Importance: 5 · Confidence: 1_
