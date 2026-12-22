---
type: FileRead
title: Read gateway control dispatch module
description: /home/davec/.hermes/hermes-agent/gateway/control_dispatch.py
resource: agentmemory://observation/obs_mxyf3r4f_65e92d90ac27
tags: ["Python asyncio", "ThreadPoolExecutor", "control dispatcher", "verb-based routing", "gateway control workers", "fileread"]
timestamp: 2026-12-22T08:04:06.543058+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

The agent read control_dispatch.py, which implements ControlRequestDispatcher for POSIX control workers. It isolates incoming control requests by verb into dedicated thread pools so cron fires and hosted-producer callbacks cannot block identify/session-ticket work, and shuts down executors without waiting on in-flight futures during listener shutdown.

## Facts
- File defines ControlRequestDispatcher class with verb-separated ThreadPoolExecutor pools
- Dedicated executors: hosted-producer, cron-fire, cron-run-now, plus default _controls pool
- dispatch() parses JSON envelope, extracts verb, routes handler to matching executor via run_in_executor
- close() shuts down all executors with wait=False and cancel_futures=True to avoid blocking shutdown
- File is 41 lines, 2101 bytes, not truncated

## Concepts
- Python asyncio
- ThreadPoolExecutor
- control dispatcher
- verb-based routing
- gateway control workers

## Files
- `/home/davec/.hermes/hermes-agent/gateway/control_dispatch.py`

_Importance: 4 · Confidence: 1_
