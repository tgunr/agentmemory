---
type: Error
title: Tool call error: process_manage missing action
description: Failed attempt to use process_manage tool
resource: agentmemory://observation/obs_mwjcjep7_b918b8c89fb6
tags: ["tool schema validation", "process management", "API error handling", "error"]
timestamp: 2026-11-16T14:16:03.110110+00:00
source: agentmemory
session_id: local-d8990a682912bc769e4607cb9d9345167e788d3b6f7b6fe407e0640a823d637a
importance: 3
confidence: 1
---
# Summary

The agent attempted to manage a process using process_manage but failed because it did not specify an action. The error message provides the full parameter schema for required retries.

## Facts
- Tool 'process_manage' was called with 'limit' and 'session_id' but lacked the required 'action' argument.
- Valid actions for process_manage are: list, poll, log, wait, kill, write, submit, close, handoff.
- session_id is required for all actions except 'list'.

## Concepts
- tool schema validation
- process management
- API error handling

_Importance: 3 · Confidence: 1_
