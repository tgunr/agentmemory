---
type: Error
title: Terminal tool usage error
description: Incorrect parameter passed to terminal tool
resource: agentmemory://observation/obs_mtvv4fpu_2a46077fb8ce
tags: ["tool parameter error", "shell command execution", "error"]
timestamp: 2026-09-10T18:30:24.400471+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_133014
importance: 2
confidence: 1
---
# Summary

The tool call failed because the wrong argument name was used for the terminal tool. This is a syntax error in the tool invocation rather than a system failure.

## Facts
- The agent attempted to use the 'code' parameter in the terminal tool.
- The terminal tool requires a 'command' parameter for shell execution.
- The tool suggested using 'execute_code' for Python instead of 'terminal' with a 'code' parameter.

## Concepts
- tool parameter error
- shell command execution

_Importance: 2 · Confidence: 1_
