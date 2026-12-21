---
type: Error
title: Failed to describe skill_manage tool
description: tool_describe was called for skill_manage and returned an error
resource: agentmemory://observation/obs_mti6wyzw_2b2de7e0f527
tags: ["tool_describe", "deferrable tools", "tool_search", "error"]
timestamp: 2026-09-01T04:51:45.066058+00:00
source: agentmemory
session_id: 20260831_232740_5f9d43
importance: 2
confidence: 1
---
# Summary

tool_describe could not resolve skill_manage as a deferrable tool. This indicates the name may be incorrect or the tool should be invoked directly if already listed.

## Facts
- tool_describe was called with names ["skill_manage"]
- The response returned an empty tools object and an errors entry for skill_manage
- The error states skill_manage is not a deferrable tool
- If skill_manage is already in the tools list, call it directly; otherwise check spelling against tool_search

## Concepts
- tool_describe
- deferrable tools
- tool_search

_Importance: 2 · Confidence: 1_
