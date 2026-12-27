---
type: Search
title: Inspect bang-shell hook, submit-user-row persistence, and _emit in TUI gateway
description: Exploration of three code locations in hermes-agent TUI gateway
resource: agentmemory://observation/obs_mun37966_049886abddae
tags: ["bang shell command", "submit user row persistence", "TUI gateway event emit", "search"]
timestamp: 2026-09-29T19:46:19.562747+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

A grep-based exploration located three TUI-gateway mechanisms: the early-return bang-shell handler in the submit path, the send-time durable persistence of user rows with staged adoption, and the server event emitter gated by presentation muting. These inform how shell commands, durable transcripts, and event frames interact during a turn.

## Facts
- cli_tui_runtime_mixin.py line 102 calls self.handle_bang_shell(user_input) and returns early if truthy, before slash-command handling and user message preview.
- _persist_submit_user_row(session, text, display_kind) in tui_gateway/session_workdir.py writes the submitted user turn at send time before agent build; stages it on session["_submit_user_row"] only on successful write.
- _emit(event, sid, payload=None) in tui_gateway/server.py checks event_presentation_muted then writes a JSON event frame via write_json.

## Concepts
- bang shell command
- submit user row persistence
- TUI gateway event emit

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_tui_runtime_mixin.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
