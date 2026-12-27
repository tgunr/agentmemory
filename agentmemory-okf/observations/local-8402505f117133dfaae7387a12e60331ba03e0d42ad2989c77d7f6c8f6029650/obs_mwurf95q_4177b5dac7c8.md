---
type: file_edit
title: Patched agent-memory-infrastructure skill with Kilo model ID and .env pitfalls
description: Added newly discovered pitfalls about Kilo gateway model IDs and .env file management
resource: agentmemory://observation/obs_mwurf95q_4177b5dac7c8
tags: ["Kilo gateway model IDs", "circuit breaker", ".env file management", "agent-memory infrastructure", "file_edit"]
timestamp: 2026-11-24T13:58:11.486033+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

Patched the agent-memory-infrastructure skill's Pitfalls section to add six new pitfalls discovered during debugging: Kilo gateway model ID format (no `kilo/` prefix), invalid model IDs, circuit breaker behavior and reset, how to list valid models, and .env file hygiene using python3 dict merge instead of sed/echo appends.

## Facts
- Kilo model IDs do NOT carry the `kilo/` prefix — use `kilo-auto/efficient`, not `kilo/kilo-auto/efficient`; wrong prefix returns 404 from Kilo API, trips circuit breaker, causing `circuit_breaker_open` on all subsequent compressions even after config is corrected
- `kilo-auto/small` and `kilo-auto/balanced` are invalid model IDs; only `kilo-auto/efficient` is valid for compression
- Restart the service to reset the circuit breaker after a wrong-prefix failure
- Use `GET https://api.kilo.ai/api/gateway/v1/models` with the Kilo JWT to list valid model IDs before configuring
- `~/.agentmemory/.env` accumulates stale and duplicate active lines from repeated `sed`/`echo` appends; last active line wins but file becomes unreadable
- Use `python3` to atomically rewrite `~/.agentmemory/.env` with a dict merge instead of appending lines or running multiple `sed` calls

## Concepts
- Kilo gateway model IDs
- circuit breaker
- .env file management
- agent-memory infrastructure

## Files
- `agent-memory-infrastructure (skill)`

_Importance: 5 · Confidence: 1_
