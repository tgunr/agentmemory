---
type: Error
title: Incorrect terminal tool usage
description: Attempted to pass 'code' parameter to terminal tool
resource: agentmemory://observation/obs_mtxrq1gm_fc8d72064c85
tags: ["tool parameter mismatch", "shell command execution", "error"]
timestamp: 2026-09-12T02:30:46.243836+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_213038
importance: 2
confidence: 1
---
# Summary

The agent encountered a tool-use error because it provided a 'code' argument to the terminal tool instead of the required 'command' argument. This prevented the execution of diagnostic commands related to hermes and himalaya.

## Facts
- The user attempted to run a shell command sequence using a 'code' parameter in the terminal tool.
- The terminal tool requires the 'command' parameter for shell execution.
- The error message specifies that 'execute_code' should be used for Python instead.

## Concepts
- tool parameter mismatch
- shell command execution

_Importance: 2 · Confidence: 1_
