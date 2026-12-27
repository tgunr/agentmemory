---
type: file_edit
title: Handle unbalanced quotes in shlex.split for command arg substitution
description: methods_tools.py command substitution logic
resource: agentmemory://observation/obs_mtfbaamh_de948a5cf81c
tags: ["shlex quoting", "error handling", "command substitution", "file_edit"]
timestamp: 2026-08-30T04:30:46.598233+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A patch was applied to the command argument substitution logic in methods_tools.py. The previous code called shlex.split(arg) directly, which raises ValueError on unbalanced quotes (e.g., a user prompt containing a stray quote). The edit wraps the call in a try/except, falling back to treating the entire argument as a single token so substitution completes instead of surfacing the error to the caller.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Wrapped shlex.split(arg) in try/except ValueError to handle unbalanced quotes
- On ValueError, falls back to words = [arg] so $@ behaves like $1
- Lint passed with no issues

## Concepts
- shlex quoting
- error handling
- command substitution

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
