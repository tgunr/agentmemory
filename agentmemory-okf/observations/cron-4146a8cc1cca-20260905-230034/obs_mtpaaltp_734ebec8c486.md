---
type: Error
title: Memory tool rejected unknown action "get"
description: memory tool only supports add, replace, remove
resource: agentmemory://observation/obs_mtpaaltp_734ebec8c486
tags: ["memory tool API", "tool invocation error", "invalid action", "error"]
timestamp: 2026-09-06T04:00:43.260090+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_230034
importance: 2
confidence: 1
---
# Summary

A memory tool call attempted to retrieve stored memory using action "get", which is not supported. The tool only accepts add, replace, and remove actions. Any future attempt to inspect memory should use a different mechanism than this tool.

## Facts
- Called memory tool with action "get" and target "memory"
- Returned error: Unknown action 'get'. Use: add, replace, remove
- success: false
- Valid memory tool actions are add, replace, and remove — there is no read/get operation

## Concepts
- memory tool API
- tool invocation error
- invalid action

_Importance: 2 · Confidence: 1_
