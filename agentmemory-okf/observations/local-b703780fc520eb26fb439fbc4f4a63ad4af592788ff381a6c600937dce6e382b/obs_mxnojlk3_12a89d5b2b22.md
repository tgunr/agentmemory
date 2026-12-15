---
type: Error
title: Tool Call Error: Invalid Memory Tool Invocation
description: Attempted to call 'memory' tool via 'tool_call' wrapper
resource: agentmemory://observation/obs_mxnojlk3_12a89d5b2b22
tags: ["tool invocation error", "direct tool call", "memory management", "error"]
timestamp: 2026-12-14T19:42:54.435017+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 5
confidence: 1
---
# Summary

The agent attempted to update user profile information using a nested tool call structure, which resulted in a runtime error. The 'memory' tool must be invoked directly according to the system's tool specification.

## Facts
- Error message: 'memory' is a directly-listed tool, not a deferred one.
- The intended operation was to add user preferences (Name: TG, Timezone: CST, Email: davec@mac.com, davec@carltontc.com) to memory.
- The system requires the 'memory' tool to be called directly rather than nested within a 'tool_call' command.

## Concepts
- tool invocation error
- direct tool call
- memory management

_Importance: 5 · Confidence: 1_
