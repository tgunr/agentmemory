---
type: FileRead
title: Read classify.py MCP server classification script
description: First 80 lines of ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py
resource: agentmemory://observation/obs_mtok6t0o_08ce33e3f6b3
tags: ["MCP server classification", "FM router prompt classification", "Hermes skill", "token reduction", "fileread"]
timestamp: 2026-09-05T15:49:55.784256+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 0.9
---
# Summary

Read the first 80 lines of classify.py, which classifies a prompt using an on-device FM classifier (fm_router) and suggests which MCP servers to enable. The script maps classifier labels to Hermes mcp_servers config entries but only prints suggestions—it never edits config.yaml directly. Key components include LABEL_TO_SERVERS mapping (8 labels: redmine, git, desktop-commander, brave-search, basic-memory, context7, sequential-thinking, apple), LABEL_DESCRIPTIONS, DEFAULT_LABELS, DEFAULT_FM_ROUTER path (~/.kilo/bin/fm_router), find_fm_router(), and run_classifier(). Output was truncated mid-function at run_classifier().

## Facts
- Script is a Hermes port of the Kilo /classify command for token reduction

## Concepts
- MCP server classification
- FM router prompt classification
- Hermes skill
- token reduction

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 5 · Confidence: 0.9_
