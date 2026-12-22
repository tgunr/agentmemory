---
type: CommandRun
title: Inspect skill command discovery in Hermes agent
description: Grep for skill command functions and slash command registration clues in skill_commands.py
resource: agentmemory://observation/obs_mtf87pbo_218a40ece4f5
tags: ["skill command discovery", "slash commands", "Python grep inspection", "command registration", "commandrun"]
timestamp: 2026-08-30T03:04:46.833067+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

The agent searched the Hermes skill command module to understand how slash commands are discovered and registered. The grep returned only function definitions and a few relevant comment/check lines, not the full implementation.

## Facts
- Command ran in /Users/davec/.hermes after cd ~/.hermes.
- grep searched hermes-agent/agent/skill_commands.py for get_skill_commands, scan_skill_commands, slash_command, name:, quick_command, classify, and optimize.
- Output found scan_skill_commands defined at line 424.
- Output found a check for empty cmd_name around line 499 and a comment about dedup on the resolved slug rather than the raw name around line 514.
- Output found get_skill_commands defined at line 550.
- Command exited with code 0; no error output.

## Concepts
- skill command discovery
- slash commands
- Python grep inspection
- command registration

## Files
- `hermes-agent/agent/skill_commands.py`

_Importance: 3 · Confidence: 1_
