---
type: FileRead
title: Read classify.py script for MCP server suggestion
description: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py (lines 1-80 of 187)
resource: agentmemory://observation/obs_mto64wcq_bef8c3b0df02
tags: ["MCP server classification", "fm_router on-device classifier", "token reduction", "prompt classification", "fileread"]
timestamp: 2026-09-05T09:16:32.327597+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

Read the first 80 lines of classify.py, which implements prompt classification to suggest which MCP servers to enable. The script wraps the fm_router binary, maps classifier labels to Hermes MCP server names, and only prints suggestions without modifying config.yaml. Key mappings and default paths were captured before truncation.

## Facts
- File is Hermes port of Kilo `/classify` command for token reduction
- Runs on-device FM classifier (`~/.kilo/bin/fm_router`) on prompts and maps labels to MCP server names
- Prints suggestions only; never edits config.yaml itself
- LABEL_TO_SERVERS maps 8 labels (redmine, git, desktop-commander, brave-search, basic-memory, context7, sequential-thinking, apple) to server lists
- DEFAULT_FM_ROUTER is ~/.kilo/bin/fm_router with fallbacks to ~/.config/kilo/bin/fm_router and ~/.startup/.kilo/bin/fm_router
- CONFIDENCE_WARN threshold is 0.8
- File is 187 lines, 6858 bytes; output truncated at line 80

## Concepts
- MCP server classification
- fm_router on-device classifier
- token reduction
- prompt classification

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 5 · Confidence: 1_
