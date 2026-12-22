---
type: CommandRun
title: Inspected Hermes gateway platform states
description: Ran python3 one-liner to dump /Users/davec/.hermes/gateway_state.json
resource: agentmemory://observation/obs_mx8zs83y_6a1b5ea6333e
tags: ["gateway state", "platform connection status", "bluebubbles", "writer_pid", "commandrun"]
timestamp: 2026-12-04T13:01:00.046483+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 3
confidence: 1
---
# Summary

A terminal command read the Hermes gateway state JSON file and printed platform connection statuses. Telegram and email are connected and healthy, while bluebubbles has been disconnected since August 2026 and requires attention. This reveals which messaging platforms are currently operational for the agent.

## Facts
- Command exited with code 0 and status ok; duration 870 ms
- Telegram platform state: connected, updated 2026-12-03T18:41:25.526928+00:00, writer_pid 25990
- Email platform state: connected, updated 2026-12-04T11:21:53.125204+00:00, writer_pid 25990
- Bluebubbles platform state: disconnected, needs_attention true, updated 2026-08-27T13:59:36.298579+00:00, writer_pid 7814
- Top-level writer_pid is None
- Command was auto-approved via a previously saved 'always' approval for script execution via -c flag

## Concepts
- gateway state
- platform connection status
- bluebubbles
- writer_pid

## Files
- `/Users/davec/.hermes/gateway_state.json`

_Importance: 3 · Confidence: 1_
