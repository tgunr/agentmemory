---
type: FileRead
title: Inspected classify.py in Hermes autonomous-ai-agents skill
description: Listed classify scripts directory and viewed first 60 lines of classify.py
resource: agentmemory://observation/obs_mtokr1j0_adcc0693de5d
tags: ["MCP server suggestion", "prompt classification", "token reduction", "fm_router", "classify.py", "fileread"]
timestamp: 2026-09-05T16:05:40.089297+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Read the classify scripts directory and the head of classify.py to understand how the Hermes autonomous-ai-agents skill classifies prompts and suggests MCP servers. The script is a port of Kilo's /classify command, invokes fm_router on-device, and outputs non-binding server toggle suggestions.

## Facts
- Directory ~/.hermes/skills/autonomous-ai-agents/classify/scripts/ contains _hermes_home.py, apply_classify.py, classify.py, optimize.py
- classify.py is a Hermes port of the Kilo /classify command for token reduction via MCP server suggestions
- It runs on-device FM classifier ~/.kilo/bin/fm_router and maps labels to MCP server names, printing suggestions only without editing config.yaml
- LABEL_TO_SERVERS maps 8 labels: redmine, git, desktop-commander, brave-search, basic-memory, context7, sequential-thinking, apple to server lists
- CONFIDENCE_WARN threshold is 0.8; DEFAULT_FM_ROUTER resolves via ~/.kilo/bin/fm_router

## Concepts
- MCP server suggestion
- prompt classification
- token reduction
- fm_router
- classify.py

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `~/.kilo/bin/fm_router`

_Importance: 5 · Confidence: 1_
