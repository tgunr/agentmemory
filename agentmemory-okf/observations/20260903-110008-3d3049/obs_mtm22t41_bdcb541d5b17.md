---
type: CommandRun
title: Check if BetterTouchTool process is running
description: Terminal command: ps aux | grep "MacOS/BetterTouchTool$" | grep -v grep
resource: agentmemory://observation/obs_mtm22t41_bdcb541d5b17
tags: ["process monitoring", "macOS", "BetterTouchTool", "ps aux", "commandrun"]
timestamp: 2026-09-03T21:47:23.996880+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to verify whether the BetterTouchTool macOS application process is active. The grep returned a matching process (PID 34384) running from the Setapp installation directory, confirming BetterTouchTool is currently running.

## Facts
- BetterTouchTool is running as user davec with PID 34384
- Process path: /Applications/Setapp/BetterTouchTool.app/Contents/MacOS/BetterTouchTool
- Command exited with code 0, confirming the process exists

## Concepts
- process monitoring
- macOS
- BetterTouchTool
- ps aux

## Files
- `/Applications/Setapp/BetterTouchTool.app/Contents/MacOS/BetterTouchTool`

_Importance: 2 · Confidence: 1_
