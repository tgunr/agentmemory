---
type: Search
title: Located fm_router binary and kilo config directory
description: Search for fm_router and urgency references in agent skills
resource: agentmemory://observation/obs_my0k63gt_00445f6aff06
tags: ["fm_router", "kilo configuration", "search"]
timestamp: 2026-12-23T20:01:26.285206+00:00
source: agentmemory
session_id: local-6d50f76be3b88373212cf80d20656d9aff9321b3296fde8251908d5fc32967fa
importance: 2
confidence: 1
---
# Summary

A discovery command located the fm_router executable under ~/.startup/.kilo/bin and enumerated the kilo configuration directory contents. No urgency-related references were found in the autonomous-ai-agents skill directory.

## Facts
- Found /Users/davec/.startup/.kilo/bin/fm_router binary
- ~/.config/kilo contains kilo.json, kilo.jsonc, multiple .bak config files, plugins, agents, command, node_modules, qdrant_workspace_map.json
- No matches for "urgency" or "urgent" in ~/.hermes/skills/autonomous-ai-agents

## Concepts
- fm_router
- kilo configuration

## Files
- `/Users/davec/.startup/.kilo/bin/fm_router`

_Importance: 2 · Confidence: 1_
