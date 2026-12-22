---
type: CommandRun
title: Check for SwiftBar/Xbar menu bar apps on macOS
description: Terminal command searched Homebrew and /Applications for bar utilities
resource: agentmemory://observation/obs_mtlp2drn_155dac3e4434
tags: ["menu bar app", "SwiftBar", "Xbar", "macOS", "Homebrew", "commandrun"]
timestamp: 2026-09-03T15:43:09.102333+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 2
confidence: 1
---
# Summary

A terminal command checked whether SwiftBar or Xbar menu bar utilities are installed on the system, searching both Homebrew packages and /Applications .app bundles. No installations were detected, indicating these tools are not present on this machine.

## Facts
- Command: brew list 2>/dev/null | grep -i "swiftbar\|xbar"; ls /Applications/*.app 2>/dev/null | grep -i "bar"; echo done
- No Homebrew packages matching swiftbar or xbar were found
- No .app bundles containing "bar" were found in /Applications
- Output was only "done"; exit code 0

## Concepts
- menu bar app
- SwiftBar
- Xbar
- macOS
- Homebrew

## Files
- `/Applications`

_Importance: 2 · Confidence: 1_
