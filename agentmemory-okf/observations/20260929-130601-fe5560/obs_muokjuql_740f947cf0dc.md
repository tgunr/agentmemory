---
type: file_edit
title: Simplify bang mode comment in methods_prompt.py
description: Removed opt-in side-channel row documentation from bang shell-mode comment
resource: agentmemory://observation/obs_muokjuql_740f947cf0dc
tags: ["bang shell mode", "hermes_cli", "tui_gateway", "display_kind", "file_edit"]
timestamp: 2026-09-30T20:39:47.034575+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A patch simplified the doc comment for the ``!<command>`` shell-mode in methods_prompt.py, removing language about optional side-channel transcript rows (display_kind="bang") and clarifying that a bang turn lives entirely on the wire with no model invocation and no transcript impact. The change preserves the CLI invariant of zero tokens and untouched prompt cache. The timeout constant remained at 120 seconds.

## Facts
- Edited /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Removed comment lines about writing user row + output row with display_kind="bang" side-channel rows only when client opted in
- Simplified comment to state bang turn lives entirely on the wire, keeping CLI invariant of zero tokens and untouched prompt cache
- _BANG_EXEC_TIMEOUT = 120 unchanged, matches hermes_cli.bang_shell.DEFAULT_TIMEOUT
- Patch applied successfully, lint status ok

## Concepts
- bang shell mode
- hermes_cli
- tui_gateway
- display_kind

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
