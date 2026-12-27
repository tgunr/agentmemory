---
type: FileRead
title: Read classify.py (lines 81-175) — classifier CLI and fm_router integration
description: autonomous-ai-agents/classify/scripts/classify.py
resource: agentmemory://observation/obs_mto653w6_f600a67baf6e
tags: ["subprocess JSON stdin", "MCP server classification", "CLI argparse", "fm_router", "fileread"]
timestamp: 2026-09-05T09:16:42.097622+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

Inspected the second half of classify.py, covering the fm_router invocation, error handling, label-to-server mapping, suggestion printing, and CLI entry point. The design avoids shell interpolation by passing JSON on stdin and validates all subprocess outcomes.

## Facts
- run_classifier builds a JSON payload (prompt, labels, descriptions) and sends it to fm_router via stdin to avoid shell interpolation of the user prompt.
- Handles FileNotFoundError, subprocess.TimeoutExpired (30s), non-zero exit codes, and JSONDecodeError with descriptive RuntimeErrors.
- label_to_servers returns LABEL_TO_SERVERS.get(label, []) and empty list for None/none.
- print_suggestion prints label, confidence (warns if < CONFIDENCE_WARN 0.80), suggested servers, and apply instructions.
- main() parses args: positional prompt, --fm path, --list map dump, --labels comma override; exits 2 if no prompt provided.
- fm_router resolved via args.fm or find_fm_router(); labels default to DEFAULT_LABELS.

## Concepts
- subprocess JSON stdin
- MCP server classification
- CLI argparse
- fm_router

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 4 · Confidence: 1_
