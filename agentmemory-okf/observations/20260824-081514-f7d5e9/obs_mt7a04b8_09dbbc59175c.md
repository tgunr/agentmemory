---
type: CommandRun
title: Failed edit_block due to invalid JSON control characters
description: Attempt to modify context_length in wire_profiles.py
resource: agentmemory://observation/obs_mt7a04b8_09dbbc59175c
tags: ["JSON escaping", "edit_block", "control characters", "YAML CommentedMap", "commandrun"]
timestamp: 2026-08-24T13:32:42.826112+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 4
confidence: 1
---
# Summary

An attempt to use mcp__desktop_commander__edit_block to make context_length conditional on model ID in wire_profiles.py failed because the arguments contained invalid JSON control characters. The parser rejected the payload at column 136, likely due to unescaped newlines inside the old_string/new_string values. No modifications were applied to the file.

## Facts
- Target file: /Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py
- Old value: context_length hardcoded to 32768
- New value: context_length set to 262144 if "27B" in model_id else 32768
- Error: Invalid control character at line 1 column 136 in arguments JSON
- Cause: Unescaped newlines or control characters in the edit_block arguments payload
- No file changes were made; the tool call returned an error

## Concepts
- JSON escaping
- edit_block
- control characters
- YAML CommentedMap

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py`

_Importance: 4 · Confidence: 1_
