---
type: Error
title: Incorrect tool invocation method
description: Attempted to call skills_list via tool_call wrapper
resource: agentmemory://observation/obs_mxno1u5l_ea2b8724b824
tags: ["tool invocation", "direct vs deferred tool calls", "error"]
timestamp: 2026-12-14T19:29:05.769376+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 5
confidence: 1
---
# Summary

The agent attempted to use the 'tool_call' tool to invoke 'skills_list' instead of calling 'skills_list' directly. This resulted in a runtime error indicating that 'skills_list' does not support deferred execution through the 'tool_call' mechanism.

## Facts
- The tool 'skills_list' is a directly-listed tool.
- The system rejected a nested 'tool_call' invocation for 'skills_list'.
- Error message: 'skills_list' is a directly-listed tool, not a deferred one.

## Concepts
- tool invocation
- direct vs deferred tool calls

_Importance: 5 · Confidence: 1_
