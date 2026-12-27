---
type: FileRead
title: Read classify.py tail: server mapping, suggestion output, CLI entrypoint
description: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py lines 116-187
resource: agentmemory://observation/obs_mu77bn3b_ca7fe11b40cd
tags: ["prompt classification", "MCP server selection", "CLI entrypoint", "fileread"]
timestamp: 2026-09-18T16:57:23.876801+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

The inspected section implements the final classification-to-server suggestion flow and CLI interface. It maps a classifier label to MCP servers, reports confidence and suggested servers, and exits with usage guidance when no prompt is supplied.

## Facts
- label_to_servers returns LABEL_TO_SERVERS.get(label, []) and empty list for missing or "none" labels.
- print_suggestion prints label, confidence, enabled servers, and a low-confidence warning when confidence is below CONFIDENCE_WARN.
- main accepts positional prompt, --fm for fm_router path, --list, and --labels override.
- Empty prompt exits with status 2 and instructs passing prompt text or using agent fallback.
- run_classifier result is read as server or label plus confidence; enabled servers come from label_to_servers.

## Concepts
- prompt classification
- MCP server selection
- CLI entrypoint

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 3 · Confidence: 1_
