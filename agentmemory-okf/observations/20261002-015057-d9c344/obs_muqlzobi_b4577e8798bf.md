---
type: Error
title: execute_code blocked in single-query mode
description: Attempted to read imgtagplus/tags.py via hermes_tools.read_file
resource: agentmemory://observation/obs_muqlzobi_b4577e8798bf
tags: ["single-query mode", "execute_code sandbox restriction", "hermes_tools.read_file", "error"]
timestamp: 2026-10-02T06:55:37.180220+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

An attempt to read the file imgtagplus/tags.py through execute_code was rejected by the sandbox because single-query mode operates without a user present to approve arbitrary local Python execution. No code ran and no tool calls were made. The user should use standard file read tools instead.

## Facts
- Tool execute_code was called with Python code importing hermes_tools and reading /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Execution was blocked because single-query mode runs unattended without user approval for arbitrary local Python
- Error message: BLOCKED: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Suggested alternatives: use normal tools instead, or set approvals.single_query_mode to approve only if intentionally trusted
- tool_calls_made: 0, duration_seconds: 0

## Concepts
- single-query mode
- execute_code sandbox restriction
- hermes_tools.read_file

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 3 · Confidence: 1_
