---
type: Search
title: Located idle command dispatcher in gateway/run_inbound.py
description: Terminal grep found a single async definition at line 1223
resource: agentmemory://observation/obs_mufdi5qu_5b213f515d83
tags: ["Python", "async function", "grep code search", "gateway inbound handling", "idle command dispatch", "search"]
timestamp: 2026-09-24T10:12:35.088691+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

A terminal search was used to locate the idle command dispatcher implementation in the Hermes agent gateway code. The grep returned a single async function definition at line 1223, providing a precise anchor for further inspection or editing.

## Facts
- Ran grep -rn for both def _hm_dispatch_idle_commands and async def _hm_dispatch_idle_commands in gateway/run_inbound.py with --include=*.py.
- Match returned only gateway/run_inbound.py:1223 with async def _hm_dispatch_idle_commands.
- Command exited 0 with no error; no other matching lines were reported.

## Concepts
- Python
- async function
- grep code search
- gateway inbound handling
- idle command dispatch

## Files
- `~/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 3 · Confidence: 1_
