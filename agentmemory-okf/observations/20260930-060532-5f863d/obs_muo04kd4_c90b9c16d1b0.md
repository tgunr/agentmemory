---
type: file_write
title: Create Hermes argv probe script
description: Validation script for worker boot process
resource: agentmemory://observation/obs_muo04kd4_c90b9c16d1b0
tags: ["subprocess execution", "environment propagation", "Hermes worker boot", "PYTHONPATH pinning", "file_write"]
timestamp: 2026-09-30T11:08:01.430946+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 5
confidence: 1
---
# Summary

A diagnostic script was written to programmatically test whether the resolved command-line arguments (argv) correctly boot a Hermes subprocess within a specific task workspace. This ensures that PYTHONPATH pinning and module import roots are correctly propagated to child processes.

## Facts
- Script path: /Users/davec/.hermes/cache/scratch/kanban-argv-probe.py
- Goal: Verify the patched worker argv boots a real Hermes child from a task workspace
- Uses hermes_cli.kanban_db_dispatch to resolve and propagate environment variables
- Tests execution within workspace /Users/davec/.hermes/kanban/workspaces/t_08fc10a2

## Concepts
- subprocess execution
- environment propagation
- Hermes worker boot
- PYTHONPATH pinning

## Files
- `/Users/davec/.hermes/cache/scratch/kanban-argv-probe.py`

_Importance: 5 · Confidence: 1_
