---
type: CommandRun
title: Inspected _persist_submit_user_row in session_workdir.py
description: Ran grep/sed via subprocess to read Hermes TUI gateway session persistence code
resource: agentmemory://observation/obs_mun3zixf_b2de5bb3833e
tags: ["session persistence", "durable transcript", "crash persist", "user message staging and adoption", "commandrun"]
timestamp: 2026-09-29T20:08:18.576643+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

An execute_code command ran shell grep and sed against the Hermes agent source to inspect _persist_submit_user_row and session slot acquire/release logic. The grep returned the full docstring and body of _persist_submit_user_row, showing it persists the user message durably at send time and stages it in the session dict, preventing empty session rows on crash during slow builds. The output was truncated and the session_lifecycle.py sed output did not appear.

## Facts
- Function _persist_submit_user_row defined at session_workdir.py:486
- It writes the submitted user turn at send time, before agent build and turn crash persist
- Related to issue #111868: session row previously left with no message when quitting during slow first build
- Uses session.pop("_submit_user_row", None) and _write_submit_user_row(session, text, display_kind)
- Stages result in session["_submit_user_row"] only if write succeeds
- Followed by _adopt_submit_user_row at line 498 which hands the staged row to the turn as user dict
- Output was truncated after line 512; sed output for session_lifecycle.py lines 121-230 not visible
- Source path: /Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py

## Concepts
- session persistence
- durable transcript
- crash persist
- user message staging and adoption

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_lifecycle.py`

_Importance: 5 · Confidence: 1_
