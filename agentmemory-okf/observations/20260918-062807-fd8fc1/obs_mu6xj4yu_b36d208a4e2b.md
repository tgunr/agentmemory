---
type: file_edit
title: Robust shell argument splitting in quick_command_args.py
description: Added error handling for unbalanced quotes in shlex.split
resource: agentmemory://observation/obs_mu6xj4yu_b36d208a4e2b
tags: ["shell argument parsing", "shlex", "error handling", "unbalanced quotes", "file_edit"]
timestamp: 2026-09-18T12:23:17.475693+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

The CLI's command argument processing was fragile when encountering natural language strings with unbalanced quotes. This change implements a fallback to whitespace splitting to ensure the dispatch mechanism remains robust.

## Facts
- The previous implementation used shlex.split(arg) directly, which would raise a ValueError on unbalanced quotes.
- The patch introduces a try-except block to catch ValueError during shell splitting.
- Fallback mechanism uses simple whitespace splitting (arg.split()) when shlex fails, allowing natural language prompts to pass through without crashing.

## Concepts
- shell argument parsing
- shlex
- error handling
- unbalanced quotes

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/quick_command_args.py`

_Importance: 5 · Confidence: 1_
