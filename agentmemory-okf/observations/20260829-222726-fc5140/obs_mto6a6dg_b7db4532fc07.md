---
type: file_edit
title: Add _substitute_quick_command_args helper to methods_tools.py
description: Expand $1/$@ placeholders in quick-command templates with shell-escaped args
resource: agentmemory://observation/obs_mto6a6dg_b7db4532fc07
tags: ["quick command dispatch", "shell escaping", "shlex", "placeholder substitution", "file_edit"]
timestamp: 2026-09-05T09:20:38.593301+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A new helper was inserted ahead of _dispatch_quick to expand $1 and $@ placeholders in quick-command templates. It shell-escapes the full prompt for $1 and each tokenized word for $@, with a fallback to whole-arg semantics when shlex.split fails on unbalanced quotes.

## Facts
- Added function _substitute_quick_command_args(cmd, arg) in /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py before _dispatch_quick
- $1 replaced with full prompt shell-escaped via shlex.quote(arg)
- $@ replaced with each whitespace-separated word individually shell-escaped, joined by spaces
- Uses shlex.split(arg) to tokenize; on ValueError (unbalanced quote) falls back to treating whole arg as single token
- If arg is empty/falsy, cmd returned unchanged
- Unrecognized $ sequences left untouched (only $1 and $@ replaced)
- lint status ok

## Concepts
- quick command dispatch
- shell escaping
- shlex
- placeholder substitution

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
