---
type: discovery
title: Skill Discovery: optimize
description: Details of the unified model routing and MCP classification skill
resource: agentmemory://observation/obs_muqkuzce_fd3d443fb69a
tags: ["model routing", "MCP classification", "slash commands", "config path resolution", "agentmemory", "discovery"]
timestamp: 2026-10-02T06:23:58.571329+00:00
source: agentmemory
session_id: 20261002_012002_5c93fd
importance: 7
confidence: 1
---
# Summary

The user inspected the 'optimize' skill, which provides a unified workflow for optimizing model selection and MCP tool availability. This skill is critical for cost and latency efficiency by running both the model router and the MCP classifier simultaneously.

## Facts
- The 'optimize' skill combines model routing (via router.py) and MCP classification (via classify.py).
- It suggests both the cheapest viable model and the minimal MCP server set in one pass.
- Suggestions are saved to <hermes_home>/.optimize_last.json for persistence.
- 'agentmemory' is the only permanent MCP server and must never be disabled.
- Config resolution uses get_hermes_home() / "config.yaml" to ensure compatibility across root and profile contexts.

## Concepts
- model routing
- MCP classification
- slash commands
- config path resolution
- agentmemory

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/router.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/_hermes_home.py`

_Importance: 7 · Confidence: 1_
