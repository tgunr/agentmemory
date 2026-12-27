---
type: file_edit
title: Add bang shell mode interception to prompt method
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_muokiwd0_7d816c600cd0
tags: ["bang shell mode", "walrus operator :=", "Python 3.8+ requirement", "file_edit"]
timestamp: 2026-09-30T20:39:02.482479+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A patch added bang shell mode handling to the prompt method in methods_prompt.py. The new code intercepts submissions starting with ! after session resolution, refusing if the session is busy or routing to _run_bang_turn otherwise. LSP diagnostics flag undefined helpers (_is_bang_submission, _err) and a Python 3.8+ walrus operator requirement.

## Facts
- Inserted 9 lines after session resolution and before DeliveryAuthor import in methods_prompt.py
- Bang shell mode: leading ``!`` submission runs shell command directly, never reaches the agent
- Interception sits after session resolution but before busy queue / transcript writes / agent build
- Returns error 4009 "session busy" if session.get("running") is true
- Calls _run_bang_turn(rid, sid, session, text) for bang submissions
- LSP errors: walrus operator := requires Python 3.8+, _is_bang_submission and _err are undefined
- Lint status ok; diff applied at line 653

## Concepts
- bang shell mode
- walrus operator :=
- Python 3.8+ requirement

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
