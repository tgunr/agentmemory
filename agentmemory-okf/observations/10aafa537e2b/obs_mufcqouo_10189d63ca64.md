---
type: CommandRun
title: grep for user_input and message handling in tui_gateway
description: Searched ~/.hermes/hermes-agent/tui_gateway for input processing patterns
resource: agentmemory://observation/obs_mufcqouo_10189d63ca64
tags: ["user input processing", "message envelope relay", "session compression", "commandrun"]
timestamp: 2026-09-24T09:51:13.482798+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Ran a recursive grep in the tui_gateway package to locate user_input and message handling code. Found input extraction in methods_session.py around line 1133, validation at line 1139, and propagation at line 1146, plus envelope relay references in change_watcher.py and a session.compress docstring at line 1869.

## Facts
- tui_gateway/change_watcher.py:179 references envelopes written by AGENT process via tools.bot_relay.enqueue_envelope
- tui_gateway/methods_session.py:1133 extracts user_input = params.get("input") or ""
- tui_gateway/methods_session.py:1139 validates template/instructions/user_input presence
- tui_gateway/methods_session.py:1146 passes user_input and template into a session method call
- tui_gateway/methods_session.py:1869 documents session.compress with before/after summary + messages

## Concepts
- user input processing
- message envelope relay
- session compression

## Files
- `tui_gateway/change_watcher.py`
- `tui_gateway/methods_session.py`

_Importance: 5 · Confidence: 1_
