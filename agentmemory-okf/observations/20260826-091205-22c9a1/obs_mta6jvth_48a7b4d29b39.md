---
type: FileRead
title: Read push_tq_cmds.py Hermes quick-command installer
description: Script adds tq14 and tq27 quick commands to all Hermes profiles except default
resource: agentmemory://observation/obs_mta6jvth_48a7b4d29b39
tags: ["ruamel.yaml", "Hermes profiles", "quick_commands", "shell command automation", "fileread"]
timestamp: 2026-08-26T14:19:25.010924+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 2
confidence: 1
---
# Summary

The agent read a Python automation script for pushing two turboquant switch commands into Hermes profiles. The script is non-destructive and idempotent for the two command keys, but it still rewrites each eligible config.yaml after checking whether additions were needed.

## Facts
- File is /Users/davec/MCP_Local/turboquant-mlx-work/push_tq_cmds.py, 38 lines, 1400 bytes.
- Script is intended to add quick_commands tq14 and tq27 to every Hermes profile directory under /Users/davec/.hermes/profiles while excluding the default profile, since the user said all but first and default is the primary first profile.
- tq14 maps to bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14 and tq27 maps to bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 27.
- It uses ruamel.yaml with preserve_quotes=True and indent(mapping=2, sequence=4, offset=2), loads config.yaml, setdefaults quick_commands, adds only missing keys, dumps, reloads, and verifies both keys exist.
- It skips the default profile and directories without config.yaml; prints added/already status and DONE.

## Concepts
- ruamel.yaml
- Hermes profiles
- quick_commands
- shell command automation

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/push_tq_cmds.py`

_Importance: 2 · Confidence: 1_
