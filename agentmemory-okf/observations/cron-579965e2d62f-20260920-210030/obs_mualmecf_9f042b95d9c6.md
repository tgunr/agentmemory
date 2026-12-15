---
type: Error
title: Batching Error in Tool Calls
description: Attempted to execute multiple local tool calls in a single request
resource: agentmemory://observation/obs_mualmecf_9f042b95d9c6
tags: ["tool call batching", "atomic tool execution", "connector pattern", "error"]
timestamp: 2026-09-21T02:00:58.906443+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260920_210030
importance: 4
confidence: 1
---
# Summary

An attempt to perform parallel tool calls failed because the requests included local tools rather than connector tools. The system requires separate invocations for non-connector tools to avoid execution errors.

## Facts
- The user attempted to batch a calendar list operation and a system info request.
- The tool execution engine enforces a strict rule: only 'connectors__' prefixed tools can be batched.
- Local tools (non-connectors) must be invoked individually.

## Concepts
- tool call batching
- atomic tool execution
- connector pattern

_Importance: 4 · Confidence: 1_
