---
type: Error
title: Terminal tool parameter error
description: Incorrect argument passed to terminal tool
resource: agentmemory://observation/obs_mturh432_417e0feb6ab4
tags: ["tool parameter mismatch", "shell command execution", "error"]
timestamp: 2026-09-10T00:00:31.213309+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_190026
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to run a shell command through the terminal tool using the 'code' parameter, which is reserved for Python execution in other tools. The terminal tool requires the 'command' parameter for shell execution.

## Facts
- The tool call attempted to use 'code' instead of 'command' for a terminal operation.
- The command intended was 'which himalaya && himalaya account list'.

## Concepts
- tool parameter mismatch
- shell command execution

_Importance: 2 · Confidence: 0.9_
