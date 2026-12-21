---
type: CommandRun
title: Failed undo command via computer_use tool
description: computer_use rejected malformed cmd+z key action
resource: agentmemory://observation/obs_mt2xj2re_6a3549a10a91
tags: ["computer_use tool", "keyboard shortcut", "undo command", "commandrun"]
timestamp: 2026-08-21T12:32:27.574912+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 3
confidence: 1
---
# Summary

The computer_use tool attempted to execute a cmd+z undo keystroke but failed because the action string was malformed, containing embedded tool_sep and arg tags instead of a clean action format. The error prevented the undo operation from executing.

## Facts
- Tool: computer_use
- Attempted action: cmd+z (undo) keystroke
- Error: unknown action due to malformed action string containing tool_sep and arg tags
- Hook: post_tool_call
- Timestamp: 2026-08-21T12:32:27.574912+00:00

## Concepts
- computer_use tool
- keyboard shortcut
- undo command

_Importance: 3 · Confidence: 1_
