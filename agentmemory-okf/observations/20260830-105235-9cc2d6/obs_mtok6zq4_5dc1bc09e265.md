---
type: CommandRun
title: Viewed classify.py lines 80-160
description: sed -n '80,160p' ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py
resource: agentmemory://observation/obs_mtok6zq4_5dc1bc09e265
tags: ["subprocess execution", "fm_router classifier", "MCP server mapping", "JSON payload", "confidence threshold", "argparse CLI", "commandrun"]
timestamp: 2026-09-05T15:50:04.529731+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The agent inspected lines 80-160 of the classify.py script, revealing how prompts are sent to Kilo's fm_router classifier via subprocess with JSON on stdin. The code handles router errors, parses JSON output, maps classification labels to MCP servers, and prints suggestions with a 0.80 confidence warning threshold.

## Facts
- Lines 80-160 of classify.py show subprocess invocation of fm_router with JSON payload on stdin
- fm_router runs with a 30-second timeout via subprocess.run
- Non-zero fm_router exit codes and JSON decode failures raise RuntimeError
- label_to_servers returns [] for empty or "none" labels, otherwise uses LABEL_TO_SERVERS map
- print_suggestion displays label, confidence, suggested servers, and warns when confidence < 0.80
- main uses argparse with --fm, --list, and --labels flags

## Concepts
- subprocess execution
- fm_router classifier
- MCP server mapping
- JSON payload
- confidence threshold
- argparse CLI

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 4 · Confidence: 1_
