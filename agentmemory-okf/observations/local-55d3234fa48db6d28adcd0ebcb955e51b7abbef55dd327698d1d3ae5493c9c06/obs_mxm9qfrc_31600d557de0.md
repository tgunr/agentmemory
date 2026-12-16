---
type: Error
title: Invalid tool invocation: tool_call attempting to call tool_search
description: Recursive tool call restriction error
resource: agentmemory://observation/obs_mxm9qfrc_31600d557de0
tags: ["bridge tool restriction", "recursive tool calling", "tool invocation error", "error"]
timestamp: 2026-12-13T20:00:33.096565+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 5
confidence: 1
---
# Summary

An attempt was made to use the 'tool_call' bridge tool to execute a 'tool_search'. The operation failed because 'tool_search' is categorized as a bridge tool, which is prohibited for invocation via 'tool_call'.

## Facts
- The tool 'tool_call' attempted to invoke 'tool_search'
- System error: 'tool_call' cannot invoke 'tool_search' because 'tool_search' is a bridge tool
- Input query was "kanban show" with a limit of 2

## Concepts
- bridge tool restriction
- recursive tool calling
- tool invocation error

_Importance: 5 · Confidence: 1_
