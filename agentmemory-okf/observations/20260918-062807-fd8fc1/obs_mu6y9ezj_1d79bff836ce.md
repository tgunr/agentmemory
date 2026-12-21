---
type: CommandRun
title: Inspect slash_worker lifecycle and running Hermes server process
description: Execute_code diagnostic checked PID 31979 and grepped tui_gateway for slash_worker references
resource: agentmemory://observation/obs_mu6y9ezj_1d79bff836ce
tags: ["slash_worker", "TUI gateway", "Hermes agent CLI server", "RPC pool concurrency", "worker lifecycle and restart", "commandrun"]
timestamp: 2026-09-18T12:43:43.516834+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

The agent investigated the running Hermes server process and traced slash_worker references in the TUI gateway code to understand worker lifecycle and restart behavior. This matters because concurrent slash.exec commands can race on the same worker slot, so the lookup/reset logic may need synchronization.

## Facts
- PID 31979 runs as /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main --profile default serve --host 127.0.0.1 --port 0
- slash_worker appears in tui_gateway/agent_callbacks.py:472 and tui_gateway/model_switch.py:241 via _restart_slash_worker(sid, session)
- tui_gateway/compute_host.py:364 initializes slash_worker to None alongside show_reasoning
- tui_gateway/methods_session.py:356 initializes slash_worker to None alongside tool_progress_mode and tool_started_at
- tui_gateway/methods_tools.py:890-916 handles slash_worker lookup/reset; comments note slash.exec runs on the RPC pool and two concurrent commands could both see slash_worker=None
- The diagnostic command completed in 37.16 seconds with a 60 second timeout

## Concepts
- slash_worker
- TUI gateway
- Hermes agent CLI server
- RPC pool concurrency
- worker lifecycle and restart

## Files
- `tui_gateway/agent_callbacks.py`
- `tui_gateway/compute_host.py`
- `tui_gateway/methods_session.py`
- `tui_gateway/methods_tools.py`
- `tui_gateway/model_switch.py`

_Importance: 5 · Confidence: 1_
