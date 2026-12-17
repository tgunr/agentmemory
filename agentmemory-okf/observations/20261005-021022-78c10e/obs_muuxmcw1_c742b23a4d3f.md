---
type: Error
title: Terminal tool usage error
description: Incorrect parameter passed to terminal tool
resource: agentmemory://observation/obs_muuxmcw1_c742b23a4d3f
tags: ["tool invocation error", "shell command vs python execution", "error"]
timestamp: 2026-10-05T07:32:15.932516+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 2
confidence: 1
---
# Summary

An attempt was made to execute Python code via the terminal tool using the wrong argument key. This caused a tool invocation error, requiring a switch to either the shell command syntax or the dedicated Python execution tool.

## Facts
- The user attempted to run Python code using the 'terminal' tool.
- The 'terminal' tool expects a 'command' parameter for shell commands, not a 'code' parameter.
- The error message provides a correction: use 'execute_code' for Python or 'terminal(command=...)' for shell.

## Concepts
- tool invocation error
- shell command vs python execution

_Importance: 2 · Confidence: 1_
