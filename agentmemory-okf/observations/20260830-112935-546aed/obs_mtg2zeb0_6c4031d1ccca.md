---
type: FileRead
title: initialization.py background sync and watch service startup
description: basic_memory/services/initialization.py lines 90-167
resource: agentmemory://observation/obs_mtg2zeb0_6c4031d1ccca
tags: ["background sync", "watch service", "asyncio tasks", "circular import avoidance", "Python", "fileread"]
timestamp: 2026-08-30T17:26:07.399104+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

Read initialization.py showing how Basic Memory starts background project sync and the file watch service. The code filters projects by syncability, launches non-blocking sync tasks, then runs the watch service, all constrained optionally by BASIC_MEMORY_MCP_PROJECT to prevent duplicate watchers across multiple MCP processes.

## Facts
- Environment variable BASIC_MEMORY_MCP_PROJECT constrains both background sync and watch service to a single project
- Background sync tasks are created with asyncio.create_task and intentionally not awaited, allowing non-blocking startup
- Watch service is started via watch_service.run() after sync tasks are launched
- Projects are filtered using app_config.is_locally_syncable to prevent adopting process cwd as project root (issue #949)
- Imports of WatchService and get_sync_service are delayed inside functions to avoid circular imports
- initialize_app function defined at line 170 handles full application initialization including database migrations

## Concepts
- background sync
- watch service
- asyncio tasks
- circular import avoidance
- Python

## Files
- `/Users/davec/.local/share/uv/tools/basic-memory/lib/python3.12/site-packages/basic_memory/services/initialization.py`

_Importance: 4 · Confidence: 1_
