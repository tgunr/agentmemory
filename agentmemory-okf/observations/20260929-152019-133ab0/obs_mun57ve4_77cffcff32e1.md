---
type: FileRead
title: Read kanban_db_dispatch.py
description: Inspecting the dispatcher module for task management and worker lifecycle.
resource: agentmemory://observation/obs_mun57ve4_77cffcff32e1
tags: ["circuit breaker pattern", "worker lifecycle management", "error accounting", "concurrency control", "log rotation", "fileread"]
timestamp: 2026-09-29T20:42:47.595745+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

The agent read the beginning of the kanban_db_dispatch.py file to understand the dispatcher's core logic. This module manages worker lifecycles, error handling, and task state transitions within the Hermes system.

## Facts
- The file implements crash/stale/orphan detection, failure accounting, and a respawn circuit breaker.
- DEFAULT_FAILURE_LIMIT is set to 2 before a task is moved to 'blocked' status.
- Implements memory-aware concurrency caps and worker log rotation (2 MiB limit).
- Uses a grace period (KANBAN_TERMINAL_TIMEOUT_GRACE_SECONDS) for terminal board calls before timeout.
- Includes logic to auto-block tasks on specific auth/quota error patterns to prevent retry storms.

## Concepts
- circuit breaker pattern
- worker lifecycle management
- error accounting
- concurrency control
- log rotation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
