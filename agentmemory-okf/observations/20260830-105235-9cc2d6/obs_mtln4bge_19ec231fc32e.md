---
type: FileRead
title: Viewed optimize skill definition
description: Combined model routing and MCP classification skill
resource: agentmemory://observation/obs_mtln4bge_19ec231fc32e
tags: ["model routing", "MCP classification", "config path resolution", "permanent MCP server", "fileread"]
timestamp: 2026-09-03T14:48:40.185042+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The optimize skill combines model selection and MCP server classification into one workflow. It saves suggestions under the active Hermes home and applies changes only after acceptance, while protecting agentmemory and resolving config through Hermes core conventions.

## Facts
- Skill name: optimize, version 1.0.0, author Hermes Agent, license MIT.
- Runs model routing via model-selection-routing/scripts/router.py and MCP classification via classify/scripts/classify.py.
- Combined entry point is ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py.
- Saves prompt and suggestion to get_hermes_home()/.optimize_last.json.
- agentmemory is the only permanent MCP server and must never be disabled.
- Config resolution uses get_hermes_home()/config.yaml, not a hardcoded profiles/default path.
- Saved suggestions can be re-applied with optimize.py --apply-last.

## Concepts
- model routing
- MCP classification
- config path resolution
- permanent MCP server

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
