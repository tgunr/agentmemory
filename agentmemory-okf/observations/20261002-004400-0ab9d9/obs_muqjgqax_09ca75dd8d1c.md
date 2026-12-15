---
type: FileRead
title: Read kanban_watchers.py implementation
description: Inspecting the kanban dispatcher boot and watcher logic
resource: agentmemory://observation/obs_muqjgqax_09ca75dd8d1c
tags: ["singleton lock", "asyncio loop", "config management", "kanban dispatcher", "fileread"]
timestamp: 2026-10-02T05:44:54.053591+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

Read the implementation of the kanban dispatcher in kanban_watchers.py. This reveals how the system handles concurrency via a singleton lock and how it provides configuration-based toggles for the dispatching mechanism.

## Facts
- The kanban dispatcher can be disabled via HERMES_KANBAN_DISPATCH_IN_GATEWAY env var or kanban.dispatch_in_gateway config.
- Uses a singleton lock file at .dispatcher.lock to ensure only one gateway instance runs the dispatcher.
- The dispatcher runs an async loop (_kanban_dispatcher_watcher) that executes dispatch tasks in a separate thread every interval.
- The boot process resolves config, kanban_db, and the singleton lock.

## Concepts
- singleton lock
- asyncio loop
- config management
- kanban dispatcher

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers.py`

_Importance: 5 · Confidence: 1_
