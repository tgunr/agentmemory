---
type: CommandRun
title: RAM cleanup script killed Google Drive then exited with code 255
description: Terminal command to free memory by killing background apps on macOS
resource: agentmemory://observation/obs_mta5rrit_0cd7fdb4ee53
tags: ["macOS memory management", "process termination", "pkill", "shell scripting", "commandrun"]
timestamp: 2026-08-26T13:57:33.075009+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 4
confidence: 1
---
# Summary

A macOS terminal command attempted to free RAM by killing background utility apps. It measured 9.4 GiB free before cleanup, successfully killed Google Drive, then exited with code 255, halting the loop before the remaining apps could be targeted.

## Facts
- Defined ram_free() function computing (free + inactive pages) * pagesize / 1073741824 using sysctl hw.pagesize and vm_stat
- Reported "Before: 9.4 GiB free"
- Successfully killed process matching "Google Drive"
- Loop attempted patterns: Google Drive, CleanShot X, ScreenFloat, Dropzone 5, PopClip, Paletro, Supercharge, Typinator, Hazel, Raycast, Paste
- Command exited with code 255 after killing Google Drive, preventing remaining apps from being processed
- Environment is macOS (sysctl, vm_stat)

## Concepts
- macOS memory management
- process termination
- pkill
- shell scripting

_Importance: 4 · Confidence: 1_
