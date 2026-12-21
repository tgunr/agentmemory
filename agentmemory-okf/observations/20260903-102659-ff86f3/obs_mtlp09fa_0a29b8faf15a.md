---
type: Error
title: execute_code blocked: arbitrary Python with subprocess calls
description: Attempted to fetch kilo.ai API docs via curl piped through Python
resource: agentmemory://observation/obs_mtlp09fa_0a29b8faf15a
tags: ["execute_code", "shell command blocking", "single_query_mode", "安全审批边界", "error"]
timestamp: 2026-09-03T15:41:30.162371+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 5
confidence: 1
---
# Summary

An attempt to fetch and strip HTML from the Kilo AI gateway API reference using execute_code was blocked by the safety policy. The tool prohibits arbitrary local Python that spawns subprocesses in single-query mode where no user can approve the shell command. This highlights the approval boundary around execute_code and the need to use standard tools for web fetching.

## Facts
- Tool execute_code was called with Python code invoking terminal() to run curl against https://kilo.ai/docs/gateway/api-reference
- Execution was BLOCKED because execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Single-query mode (-q) has no user present to approve, so the block applies
- Suggested alternatives: use normal tools instead, or set approvals.single_query_mode: approve if the run is intentionally trusted
- tool_calls_made: 0, duration_seconds: 0

## Concepts
- execute_code
- shell command blocking
- single_query_mode
- 安全审批边界

## Files
- `https://kilo.ai/docs/gateway/api-reference`

_Importance: 5 · Confidence: 1_
