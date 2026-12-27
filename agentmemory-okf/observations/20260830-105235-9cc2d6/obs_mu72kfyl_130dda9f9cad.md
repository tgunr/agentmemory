---
type: CommandRun
title: Inspected classify.py script and located error string
description: Terminal command read head of file and grepped for error message
resource: agentmemory://observation/obs_mu72kfyl_130dda9f9cad
tags: ["MCP server suggestion", "on-device FM classifier", "prompt classification", "Kilo command port", "commandrun"]
timestamp: 2026-09-18T14:44:16.453912+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the first 50 lines of classify.py and searched for the error string "No prompt argument". The script classifies user prompts using an on-device FM router and suggests which MCP servers to enable, but does not apply config changes itself. The error message source was found at line 163.

## Facts
- File path: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py
- Script is Hermes port of Kilo `/classify` command for token reduction
- Runs on-device FM classifier at ~/.kilo/bin/fm_router on user prompt
- Maps classifier labels to MCP server names via LABEL_TO_SERVERS dictionary
- Prints suggestions only; never edits config.yaml directly
- Error string "No prompt argument" located at line 163
- Supported labels include redmine, git, desktop-commander, brave-search, basic-memory, context7, sequential-thinking, apple

## Concepts
- MCP server suggestion
- on-device FM classifier
- prompt classification
- Kilo command port

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 3 · Confidence: 1_
