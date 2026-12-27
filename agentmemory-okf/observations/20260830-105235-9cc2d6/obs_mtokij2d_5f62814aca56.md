---
type: Search
title: slash.exec architecture and slash_worker references
description: grep across tui_gateway for slash.exec, slash_worker, _run_slash_worker patterns
resource: agentmemory://observation/obs_mtokij2d_5f62814aca56
tags: ["slash.exec", "_SlashWorker subprocess", "slash_worker restart", "command.dispatch fallthrough", "tui_gateway architecture", "search"]
timestamp: 2026-09-05T15:59:02.877660+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Searched for slash.exec implementation across the hermes-agent tui_gateway package. Found that slash.exec routes to a persistent _SlashWorker subprocess (tui_gateway.slash_worker module) spawned on demand, with restart logic distributed across session lifecycle, compression, agent callbacks, model switching, and prompt turn modules. methods_slash.py holds the slash.exec helper implementations.

## Facts
- slash.exec is registered as a command in server.py line 172 alongside shell.exec and session commands
- _SlashWorker is the persistent HermesCLI subprocess for slash commands, spawned via `python -m tui_gateway.slash_worker --session-key` (server.py lines 225-232)
- _restart_slash_worker function defined at server.py line 1869
- slash_worker restart called from session_lifecycle.py (lines 265, 308), session_compression.py (lines 307-309), agent_callbacks.py (line 385), model_switch.py (line 188), prompt_turn.py (lines 618, 733)
- slash_worker session key initialized to None at server.py lines 2349 and 2419
- methods_slash.py contains slash.exec helpers for live-session command output and side-effect mirroring
- AGENTS.md documents slash command flow: local handler fallthrough then slash.exec → _SlashWorker subprocess → command.dispatch
- session_notifications.py exists at ~/.hermes/hermes-agent/tui_gateway/session_notifications.py but content was truncated in output
- slash_worker is not eagerly pre-warmed; spawned on demand per slash.exec (server.py line 1027)

## Concepts
- slash.exec
- _SlashWorker subprocess
- slash_worker restart
- command.dispatch fallthrough
- tui_gateway architecture

## Files
- `~/.hermes/hermes-agent/tui_gateway/server.py`
- `~/.hermes/hermes-agent/tui_gateway/session_lifecycle.py`
- `~/.hermes/hermes-agent/tui_gateway/session_compression.py`
- `~/.hermes/hermes-agent/tui_gateway/agent_callbacks.py`
- `~/.hermes/hermes-agent/tui_gateway/model_switch.py`
- `~/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_slash.py`
- `~/.hermes/hermes-agent/tui_gateway/AGENTS.md`
- `~/.hermes/hermes-agent/tui_gateway/compute_host.py`
- `~/.hermes/hermes-agent/tui_gateway/session_notifications.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_session.py`

_Importance: 5 · Confidence: 1_
