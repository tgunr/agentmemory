---
type: FileRead
title: Read push_tq_cmds.py - Hermes quick_commands injector
description: /Users/davec/MCP_Local/turboquant-mlx-work/push_tq_cmds.py
resource: agentmemory://observation/obs_mt79wec1_6245aff184bf
tags: ["YAML configuration editing", "Hermes profiles", "non-destructive config injection", "fileread"]
timestamp: 2026-08-24T13:29:49.200250+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

Read a Python script that iterates Hermes profile directories, skips the 'default' profile, adds tq14/tq27 entries to quick_commands if missing, writes YAML with preserved formatting, and validates each file re-parses. This is an operational config-management tool for deploying switch commands across profiles.

## Facts
- 38-line Python script injects tq14 and tq27 quick_commands into all Hermes profiles except 'default'
- Uses ruamel.yaml with preserve_quotes=True to edit config.yaml non-destructively
- Only adds missing keys, verifies each config re-parses after writing
- Commands: tq14 -> bash tq_switch.sh 14, tq27 -> bash tq_switch.sh 27
- Profiles root: /Users/davec/.hermes/profiles

## Concepts
- YAML configuration editing
- Hermes profiles
- non-destructive config injection

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/push_tq_cmds.py`

_Importance: 5 · Confidence: 1_
