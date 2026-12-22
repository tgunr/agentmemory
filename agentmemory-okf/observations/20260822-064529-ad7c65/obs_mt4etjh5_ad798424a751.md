---
type: Search
title: Found _run function definition in slash_worker.py
description: Grep for def run/def _run in Hermes TUI gateway worker
resource: agentmemory://observation/obs_mt4etjh5_ad798424a751
tags: ["Python function definition", "grep pattern search", "Hermes CLI slash command worker", "search"]
timestamp: 2026-08-22T13:24:15.446448+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 2
confidence: 1
---
# Summary

A terminal grep searched slash_worker.py for function definitions matching def run or def _run. It found _run at line 93 with signature (cli: HermesCLI, command: str) -> str, but no bare def run. This locates the slash command execution entry point in the Hermes TUI gateway.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py
- Line 93: def _run(cli: HermesCLI, command: str) -> str:
- No plain def run found; only def _run exists
- Exit code 0, search successful

## Concepts
- Python function definition
- grep pattern search
- Hermes CLI slash command worker

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py`

_Importance: 2 · Confidence: 1_
