---
type: Error
title: Terminal tool usage error
description: Incorrect parameter usage in terminal command
resource: agentmemory://observation/obs_mtuup7ex_9f0541d04f0d
tags: ["terminal command execution", "API parameter error", "error"]
timestamp: 2026-09-10T01:30:47.621968+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_203040
importance: 2
confidence: 1
---
# Summary

An error occurred because the terminal tool was called with 'code' instead of 'command'. This prevented the execution of the 'himalaya account list' command.

## Facts
- The user attempted to use the 'code' parameter in the terminal tool.
- The terminal tool requires the 'command' parameter for shell execution.
- The intended command was to check for 'himalaya' and list accounts.

## Concepts
- terminal command execution
- API parameter error

_Importance: 2 · Confidence: 1_
