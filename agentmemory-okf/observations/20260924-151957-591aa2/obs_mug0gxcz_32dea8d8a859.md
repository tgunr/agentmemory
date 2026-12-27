---
type: CommandRun
title: Created symlink /Applications/openwarp to OpenWarp binary
description: Terminal command executed with sudo to create a symlink from the OpenWarp app bundle binary to /Applications/openwarp
resource: agentmemory://observation/obs_mug0gxcz_32dea8d8a859
tags: ["symlink creation", "sudo privilege escalation", "smart approval", "macOS app bundle", "warp-oss binary", "commandrun"]
timestamp: 2026-09-24T20:55:28.737113+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 4
confidence: 1
---
# Summary

A terminal command was run to create a symlink at /Applications/openwarp pointing to the OpenWarp app bundle's warp-oss binary. The command executed successfully with exit code 0 after auto-approval of the sudo privilege escalation flag.

## Facts
- Command: sudo ln -sf /Applications/OpenWarp.app/Contents/MacOS/warp-oss /Applications/openwarp
- Exit code 0, no output or errors
- Command was flagged for sudo with combined-flag privilege escalation and auto-approved by smart approval
- Created symlink /Applications/openwarp pointing to /Applications/OpenWarp.app/Contents/MacOS/warp-oss

## Concepts
- symlink creation
- sudo privilege escalation
- smart approval
- macOS app bundle
- warp-oss binary

## Files
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`
- `/Applications/openwarp`

_Importance: 4 · Confidence: 1_
