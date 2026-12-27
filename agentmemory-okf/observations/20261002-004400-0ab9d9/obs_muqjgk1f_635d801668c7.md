---
type: Search
title: Searched kanban_watchers_dispatcher.py for lifecycle terms
description: post_tool_call hook for search_files on gateway dispatcher
resource: agentmemory://observation/obs_muqjgk1f_635d801668c7
tags: ["search_files", "worker threads", "dispatcher lifecycle", "kanban watcher", "search"]
timestamp: 2026-10-02T05:44:45.934604+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 3
confidence: 1
---
# Summary

A search_files call was made against the kanban watchers dispatcher Python file to find references to lifecycle operations (start, thread, stop, shutdown). The results show the dispatcher runs per-tick board work in worker threads via _to_thread_process_service, reads settings once at boot requiring restart, and quarantines corrupt board DBs without needing a restart.

## Facts
- Tool used: search_files on /Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_dispatcher.py
- Pattern matched: start|thread|stop|shutdown
- 5 total matches found across 5 lines in the file
- Line 35: dispatch settings read once at boot (restart to apply)
- Line 122: per-tick board work runs in worker threads
- Line 125: corrupt-looking board DBs quarantined without restart
- Line 196: references file changes or gateway restart
- Line 300: tick runs via _to_thread_process_service in a fresh context

## Concepts
- search_files
- worker threads
- dispatcher lifecycle
- kanban watcher

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_dispatcher.py`

_Importance: 3 · Confidence: 1_
