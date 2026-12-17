---
type: Error
title: execute_code execution blocked
description: Attempted to query SQLite database using arbitrary Python code
resource: agentmemory://observation/obs_muq1oy97_226c04559eae
tags: ["database inspection", "security policy", "sqlite3", "unattended execution", "error"]
timestamp: 2026-10-01T21:27:24.517604+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

The attempt to run a Python script to inspect the kanban database schema and task history was blocked. The security engine prevents arbitrary local Python execution in single-query mode to avoid unapproved subprocess calls.

## Facts
- User attempted to query /Users/davec/.hermes/kanban.db using sqlite3
- Targeted task ID: t_5dcb6595
- Execution was blocked by security policy for unattended sessions

## Concepts
- database inspection
- security policy
- sqlite3
- unattended execution

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 3 · Confidence: 1_
