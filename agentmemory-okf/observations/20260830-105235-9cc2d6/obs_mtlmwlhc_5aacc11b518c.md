---
type: CommandRun
title: Read lines 200-260 of optimize.py classify script
description: Viewed apply, interactive choice, modify servers, and main argparse functions
resource: agentmemory://observation/obs_mtlmwlhc_5aacc11b518c
tags: ["CLI argument parsing", "MCP server toggle", "Model switching", "Interactive apply/modify/reject", "commandrun"]
timestamp: 2026-09-03T14:42:39.933514+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Read the middle section of optimize.py, revealing the apply pipeline that toggles MCP servers via a subprocess and emits model switch commands, plus interactive functions for user confirmation and server set modification, and the CLI argument parser for the /optimize command.

## Facts
- Command: cd ~/.hermes/skills/autonomous-ai-agents/classify/scripts; sed -n '200,260p' optimize.py
- apply() enables MCP servers by running APPLY_SCRIPT with --enable and --apply, then prints /model {provider}/{model} if model_actionable
- _interactive_choice() prompts user for apply/modify/reject and validates input as 'a', 'm', or 'r'
- _modify_servers() lets user edit the server enable set via comma/space separated input
- main() defines argparse with --prompt, --apply, --apply-last, --last, --enable, and --list arguments
- File path: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py

## Concepts
- CLI argument parsing
- MCP server toggle
- Model switching
- Interactive apply/modify/reject

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
