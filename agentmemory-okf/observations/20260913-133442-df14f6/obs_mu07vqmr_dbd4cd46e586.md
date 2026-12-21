---
type: file_edit
title: Memory entry replaced: mini-suspend RAM cleanup notes
description: post_tool_call hook on memory target
resource: agentmemory://observation/obs_mu07vqmr_dbd4cd46e586
tags: ["macOS memory management", "mini-suspend", "pkill safety", "wired memory", "file_edit"]
timestamp: 2026-09-13T19:38:38.351868+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 5
confidence: 1
---
# Summary

A memory entry documenting macOS mini-suspend RAM cleanup was edited to remove a safety warning about `pkill -f` loops killing SSH via self-matching argv. The entry still lists safe background apps to quit and memory usage context, and is now at 98% capacity.

## Facts
- Action was "replace" on memory target
- Removed parenthetical warning: never `pkill -f` in a loop because it self-matches loop argv and kills SSH
- Retained list of safe background apps to quit: Google Drive, CleanShot X, ScreenFloat, Dropzone 5, PopClip, Paletro, Supercharge, Typinator, Hazel, Raycast, Paste
- Mini-suspend context: foreground GUI apps closed; wired ~9GB + gateway ~540MB + daemons
- Operation succeeded; memory usage now 98% (4,044/4,096 chars), entry_count 15

## Concepts
- macOS memory management
- mini-suspend
- pkill safety
- wired memory

## Files
- `memory`

_Importance: 5 · Confidence: 1_
