---
type: file_edit
title: Rename bang submission check function in methods_prompt.py
description: Post-tool-call patch output
resource: agentmemory://observation/obs_muokj1o6_1e90cfc84cb9
tags: ["Python walrus operator", "function rename", "bang command handling", "file_edit"]
timestamp: 2026-09-30T20:39:09.363777+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

A patch renamed the bang-command detection call from _is_bang_submission to _bang_command in methods_prompt.py, keeping the walrus operator assignment and the session-busy guard that returns error 4009 before running a bang turn. Lint passed; Pyright reported the := operator requires Python 3.8+.

## Facts
- Replaced `_is_bang_submission(text)` with `_bang_command(text)` at line ~658 in /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Change preserves walrus operator `:=` and control flow: session busy returns error 4009, otherwise runs bang turn
- Lint status ok; Pyright diagnostic flags walrus operator as requiring Python 3.8 or newer
- Modified file: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py

## Concepts
- Python walrus operator
- function rename
- bang command handling

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
