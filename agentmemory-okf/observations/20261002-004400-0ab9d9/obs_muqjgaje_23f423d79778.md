---
type: Search
title: Search for detect_crashed_workers function failed
description: search_files returned [Errno 3] No such process for kanban_db_dispatch.py
resource: agentmemory://observation/obs_muqjgaje_23f423d79778
tags: ["file search", "kanban_db_dispatch", "search"]
timestamp: 2026-10-02T05:44:33.623687+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 3
confidence: 1
---
# Summary

A search_files operation attempted to locate the function definition "def detect_crashed_workers" within kanban_db_dispatch.py but failed with OS error [Errno 3] No such process, indicating the file may not exist or is inaccessible.

## Facts
- Tool: search_files
- Pattern: "def detect_crashed_workers"
- Target file: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Error: [Errno 3] No such process
- Limit: 10, output_mode: content

## Concepts
- file search
- kanban_db_dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 3 · Confidence: 1_
