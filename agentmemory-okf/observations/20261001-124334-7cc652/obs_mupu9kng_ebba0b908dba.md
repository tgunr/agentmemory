---
type: Error
title: execute_code blocked: SQLite read attempted in unattended session
description: Python code to read task body from kanban.db was rejected by policy
resource: agentmemory://observation/obs_mupu9kng_ebba0b908dba
tags: ["execute_code blocked", "SQLite database access", "unattended session policy", "error"]
timestamp: 2026-10-01T17:59:29.735376+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

An attempt to read a task body from a local SQLite kanban database using execute_code was blocked by the safety policy. The code never ran, so no data was retrieved. This matters because it shows the boundary for arbitrary local code execution in unattended sessions and that normal tools must be used instead for database access.

## Facts
- Tool execute_code was called with Python code connecting via URI to file:/Users/davec/.hermes/kanban.db?mode=ro
- Query attempted: SELECT body FROM tasks WHERE id='t_5054147f'
- Execution was BLOCKED because execute_code runs arbitrary local Python and this is an unattended/single-query session
- Error message: single-query mode (-q) runs without a user present to approve it; use normal tools instead or set approvals.single_query_mode
- tool_calls_made: 0, duration_seconds: 0

## Concepts
- execute_code blocked
- SQLite database access
- unattended session policy

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 4 · Confidence: 1_
