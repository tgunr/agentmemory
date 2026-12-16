---
type: Error
title: Terminal tool usage error
description: Incorrect parameter usage for shell command
resource: agentmemory://observation/obs_mtte70wr_9cadb8ade7ee
tags: ["tool parameter error", "shell command execution", "error"]
timestamp: 2026-09-09T01:00:59.353071+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_200052
importance: 1
confidence: 1
---
# Summary

An attempt was made to run a shell command string using the 'code' key instead of 'command'. The terminal tool rejected the call, indicating the correct parameter name for shell commands.

## Facts
- The user attempted to pass a 'code' parameter to the terminal tool
- The terminal tool requires a 'command' parameter for shell execution
- The 'code' parameter is reserved for execute_code (Python) functionality

## Concepts
- tool parameter error
- shell command execution

_Importance: 1 · Confidence: 1_
