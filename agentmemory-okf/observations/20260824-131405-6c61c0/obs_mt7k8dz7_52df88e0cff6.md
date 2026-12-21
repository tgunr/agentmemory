---
type: CommandRun
title: Typed Terminal.app path via foreground keystrokes
description: post_tool_call hook from computer_use tool
resource: agentmemory://observation/obs_mt7k8dz7_52df88e0cff6
tags: ["foreground keystroke injection", "computer_use input automation", "commandrun"]
timestamp: 2026-08-24T18:19:04.768815+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 2
confidence: 1
---
# Summary

The computer_use tool executed a type action sending the Terminal.app path as foreground keystrokes through the global_input route. The system marked the effect as unverifiable because the driver could not confirm receipt, triggering a verify_fresh_state verdict. This indicates the target application state may need visual confirmation before proceeding.

## Facts
- Typed text "/System/Applications/Utilities/Terminal.app" (43 characters) into foreground input
- Delivery mode: foreground keystrokes via global_input route with 30ms delay
- Effect unverifiable; driver could not confirm; verdict: verify_fresh_state

## Concepts
- foreground keystroke injection
- computer_use input automation

## Files
- `/System/Applications/Utilities/Terminal.app`

_Importance: 2 · Confidence: 1_
