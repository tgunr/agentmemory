---
type: Search
title: Hermes config quick_commands searched
description: Search for optimize|quick_commands in config.yaml
resource: agentmemory://observation/obs_mtf9he3r_f723017cef1d
tags: ["Hermes quick_commands", "config.yaml route optimization", "search"]
timestamp: 2026-08-30T03:40:18.468191+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 2
confidence: 1
---
# Summary

Searched the Hermes profile config file for quick_commands and optimize patterns. The config defines quick_commands including an optimize route that executes optimize.py with type exec, along with route and classify commands for agent skill routing.

## Facts
- Searched /Users/davec/.hermes/profiles/default/config.yaml for pattern optimize|quick_commands
- Found quick_commands section with route, optimize, session-transfer commands
- optimize command: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1" type exec
- route command invokes router.py and classify.py scripts

## Concepts
- Hermes quick_commands
- config.yaml route optimization

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 2 · Confidence: 1_
