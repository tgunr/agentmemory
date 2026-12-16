---
type: Search
title: Search for worker/kanban patterns in gateway shutdown script
description: Searching /Users/davec/.hermes/hermes-agent/gateway/run_shutdown.py
resource: agentmemory://observation/obs_muqjgwek_107c078040d5
tags: ["deferred agent workers", "asyncio.Future", "lifecycle management", "shutdown sequence", "worker interruption", "search"]
timestamp: 2026-10-02T05:45:01.962400+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

The search identified how the gateway manages lifecycle for asynchronous workers during shutdown. It reveals the mechanism for tracking "deferred agent workers" that might outlive a gateway turn, ensuring they can be interrupted or accounted for during teardown.

## Facts
- The file contains logic for tracking and interrupting deferred agent workers.
- Workers are stored in a dictionary `_deferred_agent_workers` mapping asyncio.Future to agent objects.
- The `_interrupt_deferred_agent_workers` method is called during shutdown sequence.
- The system distinguishes between API workers and deferred agent workers.

## Concepts
- deferred agent workers
- asyncio.Future
- lifecycle management
- shutdown sequence
- worker interruption

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run_shutdown.py`

_Importance: 5 · Confidence: 1_
