---
type: CommandRun
title: Local Hermes gateway health and restart endpoint check
description: curl to 127.0.0.1:9120, hermes config get gateway, and grep for restart endpoints in server.py
resource: agentmemory://observation/obs_mxyf2gt6_795fafd4055e
tags: ["HTTP health check", "hermes gateway config", "loop watchdog", "bot_loop_guard", "restart endpoint", "API endpoint discovery", "commandrun"]
timestamp: 2026-12-22T08:03:06.522878+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command verified the local Hermes TUI gateway is responding (HTTP 302 on port 9120) and inspected its gateway configuration, which has watchdog and loop guard features enabled. A search for restart-related endpoints in server.py found none, indicating no self-restart API endpoint exists in the gateway code. This confirms the service is up but lacks a programmable restart mechanism.

## Facts
- HTTP GET to http://127.0.0.1:9120/ returned status 302 within a 5s timeout, confirming the local gateway is running
- hermes config get gateway shows loop_watchdog: true, loop_watchdog_max_strikes: 3, bot_loop_guard enabled with max_events 20 and 300s window
- No restart_endpoint, self_restart, request_restart, or /api/restart found in /home/davec/.hermes/hermes-agent/tui_gateway/server.py
- Only grep match was "bot_relay.outbox.drain" on line 199 of server.py
- Command completed with exit code 0 and no error; duration 2908ms

## Concepts
- HTTP health check
- hermes gateway config
- loop watchdog
- bot_loop_guard
- restart endpoint
- API endpoint discovery

## Files
- `/home/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
