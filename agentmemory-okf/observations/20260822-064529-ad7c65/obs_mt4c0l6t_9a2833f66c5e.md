---
type: CommandRun
title: grep command processing patterns in cli.py
description: Searched for cmd_original, cmd_lower, cmd_stripped, process_command, base_cmd patterns
resource: agentmemory://observation/obs_mt4c0l6t_9a2833f66c5e
tags: ["command parsing", "cli command dispatch", "string normalization", "commandrun"]
timestamp: 2026-08-22T12:05:45.408612+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

Searched cli.py for command processing patterns to understand how commands are parsed and dispatched. Found process_command at line 11771 which normalizes input into cmd_lower and cmd_original, extracts the base command word, and splits remaining parts. Also identified various command handlers including skills commands and model switching.

## Facts
- process_command method defined at line 11771 in cli.py
- cmd_lower = command.lower().strip() at line 11782
- cmd_original = command.strip() at line 11783
- _base_word = cmd_lower.split()[0].lstrip("/") at line 11788
- _rest_parts = cmd_original.split(None, 1) at line 11798
- Multiple /skills command handlers between lines 8050-8065
- Command working directory: /Users/davec/.hermes/hermes-agent
- Exit code 0, no errors

## Concepts
- command parsing
- cli command dispatch
- string normalization

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
