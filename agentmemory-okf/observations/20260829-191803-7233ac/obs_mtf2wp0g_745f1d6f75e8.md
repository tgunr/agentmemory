---
type: discovery
title: Inspect Hermes command.dispatch and classify command
description: Testing internal tui_gateway server methods and quick_commands configuration
resource: agentmemory://observation/obs_mtf2wp0g_745f1d6f75e8
tags: ["MCP servers", "command dispatch", "quick_commands", "autonomous-ai-agents", "tui_gateway", "discovery"]
timestamp: 2026-08-30T00:36:15.131790+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

Executed code via tui_gateway to probe the internal dispatch mechanism. Discovered that the 'classify' command uses an external skill script to suggest MCP server configurations based on user input.

## Facts
- The 'command.dispatch' method was called with the 'classify' name.
- The classification result for 'recommended usage of hermes for coding' returned label 'context7' with 0.90 confidence.
- 'classify' is a registered quick_command mapped to a python script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py
- The classification output suggests enabling the 'context7' server in config.yaml.

## Concepts
- MCP servers
- command dispatch
- quick_commands
- autonomous-ai-agents
- tui_gateway

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 5 · Confidence: 1_
