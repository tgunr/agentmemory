---
type: CommandRun
title: Listed kanban and dispatch Python files in agent directory
description: Ran ls ~/.hermes/hermes-agent/agent/ | grep -iE "kanban|dispatch"
resource: agentmemory://observation/obs_muqibn0i_c1011730cc48
tags: ["kanban", "tool dispatch", "Python scripts", "commandrun"]
timestamp: 2026-10-02T05:12:56.896201+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

A terminal command listed Python files in the hermes-agent agent directory matching "kanban" or "dispatch". It returned kanban_stop.py and tool_dispatch_helpers.py, suggesting task board stop logic and tool invocation dispatch helpers exist in the codebase.

## Facts
- Command searched ~/.hermes/hermes-agent/agent/ for filenames matching kanban or dispatch case-insensitively
- Found two files: kanban_stop.py and tool_dispatch_helpers.py
- Command exited with code 0 and no error

## Concepts
- kanban
- tool dispatch
- Python scripts

## Files
- `~/.hermes/hermes-agent/agent/kanban_stop.py`
- `~/.hermes/hermes-agent/agent/tool_dispatch_helpers.py`

_Importance: 2 · Confidence: 1_
