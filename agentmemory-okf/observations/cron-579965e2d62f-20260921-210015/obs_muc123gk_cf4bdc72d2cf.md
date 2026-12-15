---
type: Error
title: Tool call batching violation
description: Attempted to batch local tool and web search in one call
resource: agentmemory://observation/obs_muc123gk_cf4bdc72d2cf
tags: ["tool batching", "MCP", "tool call constraints", "error"]
timestamp: 2026-09-22T02:00:51.714772+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260921_210015
importance: 3
confidence: 1
---
# Summary

An error occurred because the agent attempted to batch a local MCP calendar tool with a web search tool. The system requires separate invocations for these different tool types.

## Facts
- The user attempted to call both `mcp__apple_mcp__calendar` and `web_search` in a single `tool_call` invocation.
- The system error specifies that only `connectors__` prefixed tools may be batched together.
- Local tools must be invoked individually.

## Concepts
- tool batching
- MCP
- tool call constraints

_Importance: 3 · Confidence: 1_
