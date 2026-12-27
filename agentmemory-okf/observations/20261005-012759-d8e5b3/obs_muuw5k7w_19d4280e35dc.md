---
type: discovery
title: Optimize skill: combined model router + MCP classifier
description: Skill definition viewed for /optimize slash command
resource: agentmemory://observation/obs_muuw5k7w_19d4280e35dc
tags: ["model routing", "MCP classification", "prompt optimization", "agentmemory permanent server", "discovery"]
timestamp: 2026-10-05T06:51:12.666000+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 6
confidence: 1
---
# Summary

The "optimize" skill routes a prompt to the cheapest viable model and trims MCP servers to a minimal set in one unified pass. It requires the Hermes venv interpreter due to yaml/hermes_cli/agent.skill_commands dependencies, saves state to the live Hermes home, and enforces agentmemory as the sole permanent MCP server.

## Facts
- Skill name "optimize" version 1.0.0, author Hermes Agent, license MIT
- Combines model routing (router.py) and MCP classification (classify.py) in one pass
- Combined script path: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Must use Hermes venv interpreter: /Users/davec/.hermes/hermes-agent/.venv/bin/python3 (needs yaml, hermes_cli, agent.skill_commands)
- Saves prompt + suggestion to get_hermes_home()/.optimize_last.json (live Hermes home, not profiles/)
- Apply from chat slash box: optimize.py --apply-last; --last shows saved suggestion; --apply classifies+applies in one go
- Permanent rule: agentmemory is the ONLY permanent server; PERMANENT_SERVERS = {"agentmemory"} enforced in apply_classify.py
- Failure mode: bare python3 lacks yaml (silently skips model routing); /usr/bin/python3 lacks hermes_cli (model-switch child fails)

## Concepts
- model routing
- MCP classification
- prompt optimization
- agentmemory permanent server

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 6 · Confidence: 1_
