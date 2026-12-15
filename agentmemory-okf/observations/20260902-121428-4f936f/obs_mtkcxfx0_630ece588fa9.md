---
type: discovery
title: Skill Definition: optimize
description: Details of the unified model routing and MCP classification skill
resource: agentmemory://observation/obs_mtkcxfx0_630ece588fa9
tags: ["MCP classification", "model routing", "slash commands", "config path resolution", "agentmemory permanent server", "discovery"]
timestamp: 2026-09-02T17:15:37.041260+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 7
confidence: 1
---
# Summary

Discovered the technical specification for the 'optimize' skill. This skill provides a unified workflow to suggest both the most cost-effective model and the minimal set of MCP servers for a given prompt, ensuring persistence and correct configuration path resolution.

## Facts
- The 'optimize' skill combines model routing (via router.py) and MCP classification (via classify.py).
- It saves suggestions to get_hermes_home()/.optimize_last.json.
- 'agentmemory' is the only permanent MCP server that must never be disabled.
- Config resolution uses get_hermes_home() / "config.yaml" to mirror Hermes core behavior.
- The script can be applied using the --apply-last flag.

## Concepts
- MCP classification
- model routing
- slash commands
- config path resolution
- agentmemory permanent server

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/_hermes_home.py`

_Importance: 7 · Confidence: 1_
