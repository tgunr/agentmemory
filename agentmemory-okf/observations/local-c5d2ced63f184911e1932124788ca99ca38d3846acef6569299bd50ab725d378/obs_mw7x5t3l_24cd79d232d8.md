---
type: Error
title: skills_list tool timed out in post_tool_call hook
description: post_tool_call hook returned pre_tool_call plugin callback timeout error
resource: agentmemory://observation/obs_mw7x5t3l_24cd79d232d8
tags: ["plugin callback timeout", "tool execution hook", "skills_list", "error"]
timestamp: 2026-11-08T14:20:06.414597+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 4
confidence: 1
---
# Summary

The skills_list tool call failed during the post_tool_call hook phase because its pre_tool_call plugin callback timed out or was still running. The tool received empty input {}. This indicates a plugin system execution delay or deadlock preventing normal tool completion.

## Facts
- Tool invoked: skills_list
- Hook phase: post_tool_call
- Tool input: empty object {}
- Error: pre_tool_call plugin callback timed out or is still running
- Timestamp: 2026-11-08T14:20:06.414597+00:00

## Concepts
- plugin callback timeout
- tool execution hook
- skills_list

_Importance: 4 · Confidence: 1_
