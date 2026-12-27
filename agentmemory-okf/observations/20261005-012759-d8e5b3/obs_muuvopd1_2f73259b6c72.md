---
type: discovery
title: optimize skill: combined model router + MCP classifier
description: Viewed the optimize skill definition (v1.0.0) from Hermes skills
resource: agentmemory://observation/obs_muuvopd1_2f73259b6c72
tags: ["model routing", "MCP classification", "optimize skill", "Hermes venv interpreter", "agentmemory permanent server", "discovery"]
timestamp: 2026-10-05T06:38:06.178235+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 6
confidence: 1
---
# Summary

The optimize skill combines model routing and MCP server classification into one pass, printing a unified suggestion and saving it to .optimize_last.json. It requires the Hermes venv interpreter to function fully, and enforces agentmemory as the sole permanent MCP server on apply.

## Facts
- Skill "optimize" runs two engines: model routing (model-selection-routing/scripts/router.py) and MCP classification (classify/scripts/classify.py)
- Combined script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Must use Hermes venv interpreter: /Users/davec/.hermes/hermes-agent/.venv/bin/python3 (needs yaml, hermes_cli, agent.skill_commands)
- bare python3 lacks yaml (model routing silently skipped); /usr/bin/python3 lacks hermes_cli (model-switch child fails)
- Saves prompt+suggestion to get_hermes_home()/.optimize_last.json; re-apply from chat with --apply-last
- Permanent rule: agentmemory is the ONLY permanent MCP server; never disable it
- Apply gated behind user accept; script handles save+ask, do not re-implement

## Concepts
- model routing
- MCP classification
- optimize skill
- Hermes venv interpreter
- agentmemory permanent server

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `model-selection-routing/scripts/router.py`
- `classify/scripts/classify.py`

_Importance: 6 · Confidence: 1_
