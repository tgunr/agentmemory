---
type: CommandRun
title: Inspecting quick_command execution logic in cli.py
description: Viewed git HEAD version of hermes-agent cli.py lines 12325-12340
resource: agentmemory://observation/obs_mt4ilwej_833b830ae7df
tags: ["quick commands", "subprocess shell=True execution", "config.yaml user-defined commands", "agent loop bypass", "commandrun"]
timestamp: 2026-08-22T15:10:17.416647+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 6
confidence: 1
---
# Summary

Retrieved and reviewed the section of cli.py that handles user-defined quick commands. The code shows these commands bypass the agent loop entirely and execute shell snippets from config.yaml using subprocess with shell=True, with an explicit comment noting this is intentional and not LLM-controlled.

## Facts
- User-defined quick commands bypass the agent loop and make no LLM call
- Quick commands are read from config.yaml under the "quick_commands" key
- Commands with type "exec" run via subprocess with shell=True
- Code comment states shell=True is intentional because quick_commands are user-defined shell snippets, not agent/LLM controlled
- Source file is ~/.hermes/hermes-agent/cli.py at HEAD revision

## Concepts
- quick commands
- subprocess shell=True execution
- config.yaml user-defined commands
- agent loop bypass

## Files
- `~/.hermes/hermes-agent/cli.py`

_Importance: 6 · Confidence: 1_
