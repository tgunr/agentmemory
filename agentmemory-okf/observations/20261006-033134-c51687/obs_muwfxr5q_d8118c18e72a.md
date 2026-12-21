---
type: CommandRun
title: Extract Hermes dashboard session token and inspect gateway probe script
description: Read token from desktop-spawned serve child PIDs and confirm probe_gateway.py availability
resource: agentmemory://observation/obs_muwfxr5q_d8118c18e72a
tags: ["Hermes Desktop gateway", "JSON-RPC over WebSocket", "session token from process env", "loopback LISTEN port discovery", "gateway.ready preamble", "renderer vs backend data bug isolation", "lsof port enumeration", "commandrun"]
timestamp: 2026-10-06T08:52:46.908499+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 6
confidence: 1
---
# Summary

The agent extracted the Hermes dashboard session token from the environment of the desktop-spawned serve child process (PID 20237) and saved it to /tmp/gw_token.txt, avoiding shell-arg exposure of the value. It then verified the probe_gateway.py helper script exists and reviewed its header, which documents probing the gateway's JSON-RPC WebSocket to distinguish backend data issues from renderer state issues.

## Facts
- Token read from environment of PID 20237 (desktop-spawned `serve` child) via `ps -E -p 20237 -ww`, grepping for HERMES_DASHBOARD_SESSION_TOKEN; token length is 43 chars
- Token written to /tmp/gw_token.txt for reuse
- Script exists: /Users/davec/.hermes/skills/software-development/hermes-desktop/scripts/probe_gateway.py
- probe_gateway.py usage: `python3 probe_gateway.py <serve_child_pid> [project_id]`; it reads the serve child's HERMES_DASHBOARD_SESSION_TOKEN from its env, probes each loopback LISTEN port, sends newline-delimited JSON-RPC over ws://127.0.0.1:{port}/api/ws?token={TOKEN}, reads past the `gateway.ready` preamble, returns first frame matching the request id
- Hardcoded PROJECT_ID = "a3db4080-5a4c-48f0-a513-c4a01de448ad" in probe_gateway.py; script uses `websockets`, `asyncio`, and `lsof -nP -p <pid> -i -sTCP:LISTEN` to find listen ports
- Probe purpose: decide whether a bad-data bug is in the backend gateway (returns N repos) or the renderer/persisted order state (UI shows M)
- Execution succeeded, exit_code 0, duration 0.19s, 2 terminal calls

## Concepts
- Hermes Desktop gateway
- JSON-RPC over WebSocket
- session token from process env
- loopback LISTEN port discovery
- gateway.ready preamble
- renderer vs backend data bug isolation
- lsof port enumeration

## Files
- `/tmp/gw_token.txt`
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/scripts/probe_gateway.py`

_Importance: 6 · Confidence: 1_
