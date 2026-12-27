---
type: file_edit
title: Memory entry updated for mini-suspend RAM management
description: Replaced mini-suspend memory guidance entry in memory store
resource: agentmemory://observation/obs_mthg0g9f_9a412a390e28
tags: ["memory management", "mini-suspend", "process termination safety", "RAM optimization", "pkill -f self-match risk", "file_edit"]
timestamp: 2026-08-31T16:18:37.775255+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The memory engine replaced the mini-suspend entry with updated RAM management guidance for a Mac mini, listing safe background apps to quit and warning against pkill -f loops that can self-match and terminate SSH. The memory store is now at 96% capacity with 11 entries.

## Facts
- Memory entry replaced with mini-suspend guidance: foreground GUI apps usually closed on mini; real memory is wired (~9GB) + gateway (~540MB) + system daemons
- 11 safe background apps listed to quit for RAM: Google Drive, CleanShot X, ScreenFloat, Dropzone 5, PopClip, Paletro, Supercharge, Typinator, Hazel, Raycast, Paste
- Warning: kill by EXACT PID only — never pkill -f in a loop (pattern self-matches loop argv and kills SSH session)
- Memory store usage: 96% (3,972/4,096 chars), entry_count: 11, operation successful

## Concepts
- memory management
- mini-suspend
- process termination safety
- RAM optimization
- pkill -f self-match risk

## Files
- `memory`

_Importance: 5 · Confidence: 1_
