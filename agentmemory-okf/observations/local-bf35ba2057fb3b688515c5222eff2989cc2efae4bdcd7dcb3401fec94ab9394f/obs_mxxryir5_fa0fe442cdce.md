---
type: CommandRun
title: Terminal command retrieved macOS display resolution
description: osascript window geometry failed; system_profiler succeeded
resource: agentmemory://observation/obs_mxxryir5_fa0fe442cdce
tags: ["macOS display resolution", "system_profiler SPDisplaysDataType", "AppleScript osascript", "终端命令执行", "commandrun"]
timestamp: 2026-12-21T21:16:11.249970+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to query System Settings window geometry via AppleScript, which failed with error -1700, but the subsequent system_profiler call successfully reported the display resolution as 5120 x 1440 at 60.00Hz. The overall command exited with code 0.

## Facts
- Command: osascript to get System Settings window position/size, then system_profiler SPDisplaysDataType for resolution
- AppleScript error: Can't make position of window 1 into type specifier (-1700)
- Display resolution: 5120 x 1440 @ 60.00Hz
- UI Looks like: 5120 x 1440 @ 60.00Hz
- Exit code: 0, duration: 1164ms, no error

## Concepts
- macOS display resolution
- system_profiler SPDisplaysDataType
- AppleScript osascript
- 终端命令执行

_Importance: 4 · Confidence: 1_
