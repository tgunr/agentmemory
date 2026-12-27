---
type: file_edit
title: Updated MCP server count documentation in classify SKILL.md
description: Patch changed server tally from 18 enabled to 22 total (20 enabled, 2 disabled)
resource: agentmemory://observation/obs_mt2zvzag_8c5058f1b685
tags: ["MCP servers", "configuration toggle", "token cost optimization", "documentation update", "file_edit"]
timestamp: 2026-08-21T13:38:28.835254+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 3
confidence: 1
---
# Summary

A documentation patch updated the MCP server count in classify/SKILL.md, correcting the tally from 18 universally enabled servers to 22 total servers with 20 enabled and 2 disabled (basic-memory and ollama-router). The revision preserves the explanation that toggling most servers to false per task reduces tool count per API call and lowers token costs.

## Facts
- Modified /Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md via patch replace mode
- Old text stated 18 MCP servers, all enabled: true
- New text states 22 MCP servers total: 20 enabled, 2 disabled (`basic-memory` and `ollama-router`)
- Change documents the toggle's purpose: flip most to false per task to reduce tools per API call and lower token cost
- Diff applied at line 86; lint skipped for .md files; operation succeeded

## Concepts
- MCP servers
- configuration toggle
- token cost optimization
- documentation update

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`

_Importance: 3 · Confidence: 1_
