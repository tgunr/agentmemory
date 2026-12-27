---
type: Search
title: Hermes config quick_commands search
description: Searched /Users/davec/.hermes/profiles/default/config.yaml for optimize|quick_command|slash
resource: agentmemory://observation/obs_mtfa9yv8_fcaabb14ac77
tags: ["quick_commands", "Hermes config", "command_allowlist", "YAML configuration", "search"]
timestamp: 2026-08-30T04:02:31.745338+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A post_tool_call search was performed on the Hermes default profile config.yaml using the pattern optimize|quick_command|slash. The search returned 21 matches, revealing a quick_commands section with route, classify, optimize, session-transfer, and session-merge subcommands, each mapped to exec-type Python scripts under ~/.hermes/skills/. This establishes the command routing configuration for the autonomous AI agent skills.

## Facts
- Total count of matches: 21
- Config file contains a command_allowlist including shell command via -c/-lc flag
- Quick commands defined: route, classify, optimize, session-transfer, session-merge
- optimize command: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1" type: exec
- classify command: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1" type: exec
- route command: python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1" type: exec
- session-transfer command: python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py "$@" type: exec

## Concepts
- quick_commands
- Hermes config
- command_allowlist
- YAML configuration

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
