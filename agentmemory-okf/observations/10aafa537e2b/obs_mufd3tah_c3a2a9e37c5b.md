---
type: FileRead
title: Read main_tui_launch.py tail (TUI resolution logic)
description: _resolve_use_tui TTY gating and interface config
resource: agentmemory://observation/obs_mufd3tah_c3a2a9e37c5b
tags: ["TUI launch resolution", "TTY gating", "config display.interface", "fileread"]
timestamp: 2026-09-24T10:01:25.729868+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

Inspected the tail of main_tui_launch.py to understand TUI launch resolution. _resolve_use_tui gates on TTY status first so non-interactive/piped invocations stay on the classic CLI, then checks explicit flags, env var, and display.interface config.

## Facts
- File has 878 total lines; read offset 850 to end
- sync_skills(quiet=True) invoked near end of module
- _resolve_use_tui(args) returns bool deciding TUI vs classic CLI launch
- Precedence: --cli forces classic; --tui forces TUI; no TTY (stdin/stdout not both ttys) forces classic
- HERMES_TUI=1 env var forces TUI; otherwise load_config display.interface == "tui" (case-insensitive) selects TUI; default classic
- TTY gate is load-bearing: prevents ambient preferences hijacking piped `hermes chat -q` (kanban workers, cron); explicit --tui still bails out on no TTY

## Concepts
- TUI launch resolution
- TTY gating
- config display.interface

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main_tui_launch.py`

_Importance: 3 · Confidence: 1_
