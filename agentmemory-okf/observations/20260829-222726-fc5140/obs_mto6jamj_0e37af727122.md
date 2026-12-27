---
type: FileRead
title: Read classify.py main/CLI logic lines 138-187
description: Viewing the CLI entrypoint of the prompt-to-MCP-server classifier script
resource: agentmemory://observation/obs_mto6jamj_0e37af727122
tags: ["Python argparse CLI", "MCP server classification", "label-to-server mapping", "subprocess/router binary invocation", "exit codes and stderr error handling", "fileread"]
timestamp: 2026-09-05T09:27:43.995356+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

The read covered the tail of classify.py showing its CLI argument handling, label mapping display, and classification execution flow. This documents how the tool invokes the fm_router binary and formats server suggestions.

## Facts
- The file contains a main(argv) function using argparse with positional prompt args and options --fm (path to fm_router binary), --list (print label-to-server map and exit), and --labels (comma-separated classifier label override).
- With --list it prints "Label -> servers map" iterating LABEL_TO_SERVERS and a "none -> (all disabled)" entry, returning 0.
- If no prompt args are given it prints a message to stderr (mirroring Kilo's fallback to the last user message) and returns exit code 2.
- It resolves fm_router via args.fm or find_fm_router(), builds labels from DEFAULT_LABELS or args.labels, and calls run_classifier(prompt, fm_router, labels), returning 1 on RuntimeError with an ERROR message to stderr.
- Classifier output is expected to be a dict with "server" or "label" and a float "confidence"; it computes enabled servers via label_to_servers and prints a suggestion via print_suggestion, returning 0.

## Concepts
- Python argparse CLI
- MCP server classification
- label-to-server mapping
- subprocess/router binary invocation
- exit codes and stderr error handling

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 4 · Confidence: 1_
