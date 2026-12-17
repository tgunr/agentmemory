---
type: Search
title: Search for platform and adapter patterns in run.py
description: Investigating gateway adapter management and resource leaks
resource: agentmemory://observation/obs_mtbl9txu_05b4bb29ad9d
tags: ["resource leak", "file descriptor exhaustion", "adapter pattern", "asyncio error handling", "reconnection logic", "search"]
timestamp: 2026-08-27T13:59:16.431299+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 8
confidence: 1
---
# Summary

The search identified a critical bug where adapter reconnection failures leak file descriptors. This occurs because failed adapters are not properly disconnected, leading to potential gateway zombie state via ulimit exhaustion.

## Facts
- A resource leak is identified in GatewayRunner._platform_reconnect_watcher.
- Failed connection attempts cause adapters to be dropped without calling disconnect(), leading to file descriptor exhaustion (approx. 12 fds/hour).
- APIServerAdapter specifically leaks SQLite file descriptors (db file and WAL sidecar).
- The leak can exhaust the default 2560-fd ulimit in ~12 hours, causing OSError: [Errno 24] Too many open files.
- The code includes a helper for dispose-with-suppression to handle half-constructed adapters during disconnect.

## Concepts
- resource leak
- file descriptor exhaustion
- adapter pattern
- asyncio error handling
- reconnection logic

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 8 · Confidence: 1_
