---
type: CommandRun
title: tool_describe reports two MCP agentmemory tools not found
description: post_tool_call hook at 2026-08-30T01:05:02.104126+00:00
resource: agentmemory://observation/obs_mtf3xpjv_f9c2216251a7
tags: ["tool discovery", "MCP tool registration", "agent memory", "commandrun"]
timestamp: 2026-08-30T01:05:02.104126+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 3
confidence: 1
---
# Summary

The post_tool_call hook ran tool_describe to verify the existence of two MCP agentmemory tools (memory_save and memory_slot_create). Both were reported as unavailable with an empty tools map, indicating they are not currently registered or loaded. The system suggested re-running tool_search to refresh discovery.

## Facts
- tool_describe was invoked with names ["mcp__agentmemory__memory_save", "mcp__agentmemory__memory_slot_create"]
- Both tools appear in the "not_found" list; the "tools" map is empty
- Hint advises re-running tool_search to refresh tool availability

## Concepts
- tool discovery
- MCP tool registration
- agent memory

_Importance: 3 · Confidence: 1_
