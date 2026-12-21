---
type: CommandRun
title: execute_code blocked: sqlite3 database read attempt rejected
description: post_tool_call hook; code did not run in unattended session
resource: agentmemory://observation/obs_muq2aqic_5219a05e9436
tags: ["execute_code security policy", "single-query mode", "sqlite3 database read", "commandrun"]
timestamp: 2026-10-01T21:44:20.912685+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 2
confidence: 1
---
# Summary

A Python snippet using sqlite3 to read task body and comments from a local kanban database was rejected by the execute_code security policy. The code never ran because single-query mode does not permit arbitrary local Python execution without user approval in an unattended session.

## Facts
- Tool execute_code was invoked with Python code to query /Users/davec/.hermes/kanban.db
- Code attempted SELECT body FROM tasks WHERE id='t_5dcb6595' and task_comments for task_id='t_5dcb6595'
- Execution was BLOCKED by policy: execute_code runs arbitrary local Python and is not allowed in unattended/single-query mode without approval
- Error message directs to use normal tools instead or set approvals.single_query_mode
- tool_calls_made: 0, duration_seconds: 0

## Concepts
- execute_code security policy
- single-query mode
- sqlite3 database read

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 2 · Confidence: 1_
