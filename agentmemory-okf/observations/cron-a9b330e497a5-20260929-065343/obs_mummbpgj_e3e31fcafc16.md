---
type: Error
title: Batching error in tool_call
description: Failed to execute multiple non-connector tool calls in a single invocation
resource: agentmemory://observation/obs_mummbpgj_e3e31fcafc16
tags: ["tool batching", "tool_call constraints", "connector batching", "error"]
timestamp: 2026-09-29T11:53:53.821491+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20260929_065343
importance: 4
confidence: 1
---
# Summary

An attempt to execute multiple disparate tool calls simultaneously failed because the batching logic is restricted to connector-type tools. The agent must retry by issuing each local tool call as a separate invocation.

## Facts
- The user attempted to batch 4 tool calls: events_fetch, reminders_fetch, mail, and location_current.
- The tool_call mechanism only allows batching for tools with 'connectors__' prefixes.
- Local tools must be invoked individually (one entry per call).

## Concepts
- tool batching
- tool_call constraints
- connector batching

_Importance: 4 · Confidence: 1_
