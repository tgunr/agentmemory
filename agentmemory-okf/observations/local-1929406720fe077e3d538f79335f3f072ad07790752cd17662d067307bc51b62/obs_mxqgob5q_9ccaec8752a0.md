---
type: Error
title: Terminal command failed due to backgrounding character
description: Attempted to run a complex command with & in a foreground terminal call
resource: agentmemory://observation/obs_mxqgob5q_9ccaec8752a0
tags: ["terminal backgrounding", "asynchronous job execution", "shell command syntax", "error"]
timestamp: 2026-12-16T18:25:55.838449+00:00
source: agentmemory
session_id: local-1929406720fe077e3d538f79335f3f072ad07790752cd17662d067307bc51b62
importance: 3
confidence: 1
---
# Summary

The agent tried to execute a multi-part shell command involving background processes using the & operator. The terminal tool rejected this as it expects foreground commands to be synchronous or explicitly marked as background tasks via tool parameters.

## Facts
- The command attempted to create a directory, run a server in the background using nohup, and perform a health check via curl.
- The execution failed because the terminal tool forbids the use of '&' for backgrounding in foreground mode.
- Error message suggests using the `background=true` parameter and `notify_on_complete=true` for asynchronous tasks.

## Concepts
- terminal backgrounding
- asynchronous job execution
- shell command syntax

## Files
- `/tmp/hermes-verify-reveal/helper.log`

_Importance: 3 · Confidence: 1_
