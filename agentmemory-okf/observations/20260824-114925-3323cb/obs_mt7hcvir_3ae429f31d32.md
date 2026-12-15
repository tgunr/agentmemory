---
type: Error
title: Incorrect tool invocation pattern
description: Attempted to call computer_use via tool_call wrapper
resource: agentmemory://observation/obs_mt7hcvir_3ae429f31d32
tags: ["tool invocation error", "direct tool call", "error"]
timestamp: 2026-08-24T16:58:35.280878+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 3
confidence: 0.9
---
# Summary

An error occurred because the agent attempted to use 'tool_call' as a wrapper for the 'computer_use' tool. The system requires direct invocation of the 'computer_use' tool when it is available in the model-facing tools list.

## Facts
- The 'computer_use' tool is not a deferrable tool.
- The model must call 'computer_use' directly rather than nesting it within a 'tool_call' action.

## Concepts
- tool invocation error
- direct tool call

_Importance: 3 · Confidence: 0.9_
