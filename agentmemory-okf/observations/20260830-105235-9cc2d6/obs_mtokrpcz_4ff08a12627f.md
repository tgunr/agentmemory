---
type: FileRead
title: Read classify.py classifier script
description: Lines 60-157 of /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py
resource: agentmemory://observation/obs_mtokrpcz_4ff08a12627f
tags: ["subprocess JSON IPC", "classifier routing", "MCP server enable/disable", "CLI argument parsing", "fileread"]
timestamp: 2026-09-05T16:06:10.946308+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Read the classify.py script which implements prompt-to-MCP-server classification by calling an external fm_router binary over stdin/stdout JSON. The script handles router discovery, subprocess execution with error handling, label-to-server mapping, and CLI suggestion output. This is core to the autonomous AI agent's server enable/disable decision logic.

## Facts
- find_fm_router() searches DEFAULT_FM_ROUTER, ~/.config/kilo/bin/fm_router, ~/.startup/.kilo/bin/fm_router and falls back to DEFAULT_FM_ROUTER
- run_classifier() invokes fm_router via subprocess.run with JSON payload on stdin, 30s timeout, parses stdout as JSON, raises RuntimeError on failure
- label_to_servers() returns [] for empty/none labels, otherwise looks up LABEL_TO_SERVERS dict
- print_suggestion() prints label, confidence, suggested servers, and warns when confidence < CONFIDENCE_WARN (0.80)
- main() uses argparse with prompt, --fm, --list, and --labels arguments

## Concepts
- subprocess JSON IPC
- classifier routing
- MCP server enable/disable
- CLI argument parsing

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 5 · Confidence: 1_
