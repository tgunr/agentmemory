---
type: FileRead
title: Read Hermes classify skill script
description: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py
resource: agentmemory://observation/obs_mtf39la7_fedc2d2bdf49
tags: ["MCP server classification", "prompt classification", "FM router", "Hermes skill", "Kilo command port", "token reduction", "fileread"]
timestamp: 2026-08-30T00:46:16.829007+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

Read the classify.py skill script which implements prompt classification to suggest which MCP servers to enable. It wraps the Kilo fm_router binary, maps classifier labels to Hermes MCP server names, and outputs suggestions without modifying config.yaml. This is the core classification logic for the autonomous-ai-agents Hermes skill.

## Facts
- Script is a Hermes port of the Kilo /classify command for token reduction
- Runs on-device FM classifier at ~/.kilo/bin/fm_router and maps labels to MCP server names
- Prints suggestions only; never edits config.yaml itself
- LABEL_TO_SERVERS maps 8 labels (redmine, git, desktop-commander, brave-search, basic-memory, context7, sequential-thinking, apple) to MCP server lists
- DEFAULT_FM_ROUTER is os.path.expanduser("~/.kilo/bin/fm_router") with fallback candidates checked in find_fm_router()
- run_classifier() sends JSON payload via stdin to fm_router with no shell interpolation of the prompt
- CONFIDENCE_WARN threshold is 0.8

## Concepts
- MCP server classification
- prompt classification
- FM router
- Hermes skill
- Kilo command port
- token reduction

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 4 · Confidence: 1_
