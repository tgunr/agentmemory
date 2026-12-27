---
type: FileRead
title: CLI command dispatch logic in cli.py
description: Viewed lines 12310-12335 showing slash command handling and quick commands
resource: agentmemory://observation/obs_mt4c0met_ed9bc4933e89
tags: ["CLI command dispatch", "Quick commands", "Agent loop bypass", "Subprocess execution", "fileread"]
timestamp: 2026-08-22T12:05:46.991985+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 3
confidence: 1
---
# Summary

Read lines 12310-12335 of cli.py to understand the CLI command dispatch mechanism. The code shows built-in slash commands and a fallback to user-defined quick commands that bypass the agent loop entirely. Exec-type quick commands use subprocess execution, and MoA one-shot mode queues a preset with automatic model restoration after the turn.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/cli.py
- Lines 12310-12335 contain command dispatch for subgoal, skin, voice, wake, busy, and indicator commands
- Quick commands bypass the agent loop and make no LLM call
- Quick commands of type "exec" use subprocess to run shell commands
- MoA one-shot queueing sets a pending agent seed and restores the previous model after the turn

## Concepts
- CLI command dispatch
- Quick commands
- Agent loop bypass
- Subprocess execution

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 3 · Confidence: 1_
