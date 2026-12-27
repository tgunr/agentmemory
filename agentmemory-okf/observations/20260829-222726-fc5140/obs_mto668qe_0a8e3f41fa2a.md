---
type: CommandRun
title: classify.py prompt handling verified
description: Ran classify.py with an explicit prompt, no prompt, and an empty string
resource: agentmemory://observation/obs_mto668qe_0a8e3f41fa2a
tags: ["classify.py", "MCP server classification", "CLI argument validation", "suggestion workflow", "commandrun"]
timestamp: 2026-09-05T09:17:35.026161+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 3
confidence: 1
---
# Summary

The test confirmed that classify.py classifies a supplied prompt and returns a suggestion rather than applying server changes directly. It also reproduced the reported CLI issue: missing or empty prompt arguments fail with RC=2 and an explanatory message.

## Facts
- Explicit prompt "search my redmine tickets and draft replies" produced label redmine with confidence 0.90 and suggested server redmine, exiting RC=0.
- Output stated this is a suggestion only; accepting it would set enabled: true for redmine and enabled: false for all other mcp_servers in config.yaml.
- No prompt argument and an empty string argument both printed "No prompt argument. In an agent session this falls back to the last user message; from CLI, pass a prompt: classify.py \"your text\"." and exited RC=2.

## Concepts
- classify.py
- MCP server classification
- CLI argument validation
- suggestion workflow

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 3 · Confidence: 1_
