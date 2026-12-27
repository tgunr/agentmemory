---
type: Search
title: Searched hermes config for 'optimize' command definition
description: post_tool_call hook from search_files
resource: agentmemory://observation/obs_mtfaps6s_16461447f21a
tags: ["Hermes YAML configuration", "command routing / skill scripts", "optimizeコマンド", "search"]
timestamp: 2026-08-30T04:14:49.586204+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 3
confidence: 1
---
# Summary

Searched the Hermes profile config.yaml for the string "optimize" and found it defines an exec command at line 13 that invokes the optimize.py skill script. The config maps named commands (classify, optimize, session-transfer, session-merge) to Python scripts under ~/.hermes/skills/, establishing the command routing layer for the agent.

## Facts
- Config file: /Users/davec/.hermes/profiles/default/config.yaml
- Search pattern: "optimize", total_count: 19 matches
- Line 13 defines 'optimize:' exec command running ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"
- Other commands in config: classify (line 9), session-transfer (line 17), session-merge (line 21)
- All commands use type: exec with python3 interpreter

## Concepts
- Hermes YAML configuration
- command routing / skill scripts
- optimizeコマンド

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
