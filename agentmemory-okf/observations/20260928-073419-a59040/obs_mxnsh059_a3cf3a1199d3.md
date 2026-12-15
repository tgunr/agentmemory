---
type: CommandRun
title: Inspect process working directory and agent path
description: Checking the current working directory of PID 34487
resource: agentmemory://observation/obs_mxnsh059_a3cf3a1199d3
tags: ["process inspection", "lsof", "working directory", "cwd", "commandrun"]
timestamp: 2026-12-14T21:32:51.837371+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

The user executed a command to identify the working directory of a specific running Python process and verify the filesystem metadata of the agent directory. This confirms the execution context and location of the hermes-agent.

## Facts
- Process PID 34487 is running python3.1
- The current working directory (cwd) for PID 34487 is /Users/davec/.hermes/hermes-agent
- The directory /Users/davec/.hermes/hermes-agent exists with permissions drwxr-xr-x

## Concepts
- process inspection
- lsof
- working directory
- cwd

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
