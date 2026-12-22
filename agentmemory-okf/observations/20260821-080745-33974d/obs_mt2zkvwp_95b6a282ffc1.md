---
type: FileRead
title: Read methods_tools.py lines 350-379
description: Hermes TUI gateway method definitions
resource: agentmemory://observation/obs_mt2zkvwp_95b6a282ffc1
tags: ["Python RPC method decorator", "CLI execution gateway", "Hermes TUI gateway", "fileread"]
timestamp: 2026-08-21T13:29:51.237504+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

Read a slice of methods_tools.py showing the tail of one RPC method and the beginning of the cli.exec method, which executes the Hermes CLI non-interactively with argument validation and blocking checks. The file is large (2574 lines) and the read was truncated, with a hint to continue at offset 380.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Read lines 350-379 of 2574 total lines; file size 100577 bytes; read was truncated
- Lines 350-366 show end of a method returning pairs, sub, canon, categories, skills, skill_count, and warning via _ok()
- Line 368 returns _err(rid, 5020, str(e)) on exception
- Line 371 defines @method("cli.exec") which runs `python -m hermes_cli.main` with argv (non-interactive only)
- cli.exec validates argv is list[str], returns error 4003 if not, and checks _cli_exec_blocked(argv) before execution

## Concepts
- Python RPC method decorator
- CLI execution gateway
- Hermes TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
