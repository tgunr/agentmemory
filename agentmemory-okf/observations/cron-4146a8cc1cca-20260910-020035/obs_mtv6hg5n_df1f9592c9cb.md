---
type: Error
title: Terminal tool usage error
description: Incorrect parameter key used for shell command
resource: agentmemory://observation/obs_mtv6hg5n_df1f9592c9cb
tags: ["tool parameter error", "shell command execution", "error"]
timestamp: 2026-09-10T07:00:41.096933+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_020035
importance: 2
confidence: 0.9
---
# Summary

An attempt was made to run shell commands using a 'code' parameter in the terminal tool. The tool rejected the call, indicating a syntax error in the tool invocation structure.

## Facts
- Tool 'terminal' received 'code' instead of 'command'
- Error message suggests using 'execute_code' for Python or 'terminal(command=...)' for shell

## Concepts
- tool parameter error
- shell command execution

_Importance: 2 · Confidence: 0.9_
