---
type: CommandRun
title: Find run entry points in slash_worker.py
description: Only _run is defined; no public run function found
resource: agentmemory://observation/obs_mt4dyzha_a8fae8e01415
tags: ["slash command worker", "Python function discovery", "commandrun"]
timestamp: 2026-08-22T13:00:29.847913+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 2
confidence: 1
---
# Summary

The grep identified a single private _run function in slash_worker.py at line 93. This helps locate the slash-command execution entry point for further inspection.

## Facts
- Command searched /Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py for "def run" or "def _run"
- Match found at line 93: def _run(cli: HermesCLI, command: str) -> str:
- No public "def run" match appeared in the grep output

## Concepts
- slash command worker
- Python function discovery

## Files
- `tui_gateway/slash_worker.py`

_Importance: 2 · Confidence: 1_
