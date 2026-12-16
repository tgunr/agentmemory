---
type: Error
title: run_javascript execution failed
description: Attempted to use unavailable tool 'set_variable_value' via JavaScript
resource: agentmemory://observation/obs_mtlrn9th_c256ab6cb86e
tags: ["tool availability", "JavaScript execution environment", "MCP (Model Context Protocol)", "error"]
timestamp: 2026-09-03T16:55:22.991630+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

An attempt was made to set a persistent variable 'kilo_usage_display' using a JavaScript function executed via the terminal. The operation failed because the 'set_variable_value' tool is not present in the agent's available toolset.

## Facts
- The command attempted to call 'ai.set_variable_value' within a 'run_javascript' tool execution.
- The error message confirms 'set_variable_value' is not an available tool in the current configuration.
- Available tools include run_javascript, memory_save, memory_recall, memory_forget, and many others, but not the requested variable setter.

## Concepts
- tool availability
- JavaScript execution environment
- MCP (Model Context Protocol)

_Importance: 4 · Confidence: 1_
