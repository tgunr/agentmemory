---
type: Error
title: Terminal tool usage error
description: Incorrect parameter passed to terminal tool
resource: agentmemory://observation/obs_mtyvd43s_380562b1ccfd
tags: ["tool usage error", "API parameter mismatch", "error"]
timestamp: 2026-09-12T21:00:27.781346+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_160019
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to execute a shell command using the 'code' parameter in the terminal tool. The tool rejected the request because 'command' is the required key for shell execution.

## Facts
- Tool 'terminal' was called with 'code' parameter instead of 'command'
- Error message specifies 'execute_code' should be used for Python code

## Concepts
- tool usage error
- API parameter mismatch

_Importance: 2 · Confidence: 0.9_
