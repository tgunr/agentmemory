---
type: Search
title: Located MessageEvent usage in gateway inbound handler
description: Grep of gateway/run_inbound.py found MessageEvent imports and many event-handling signatures
resource: agentmemory://observation/obs_mufdl6jo_bcb9f7bb1549
tags: ["MessageEvent", "gateway inbound pipeline", "Python", "SessionSource", "Discord interaction passthrough", "search"]
timestamp: 2026-09-24T10:14:56.094832+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

A grep over the Hermes gateway inbound module revealed that MessageEvent is imported from gateway.platforms.event and passed extensively through inbound handlers along with SessionSource. This maps the event routing surface and shows that Discord interaction passthrough constructs its own MessageEvent. The results are useful for tracing how incoming platform messages enter the gateway.

## Facts
- The search ran in ~/.hermes/hermes-agent and matched gateway/run_inbound.py.
- gateway/run_inbound.py imports MessageEvent and MessageType from gateway.platforms.event at line 22.
- Multiple handlers accept MessageEvent and SessionSource, including _hm_estop_turn_allowed at line 257 and async _handle_message at line 1275.
- A comment near line 1288 indicates Discord interaction passthrough builds its own MessageEvent.
- The command exited with code 0 and produced no error.

## Concepts
- MessageEvent
- gateway inbound pipeline
- Python
- SessionSource
- Discord interaction passthrough

## Files
- `~/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 2 · Confidence: 1_
