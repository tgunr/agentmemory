---
type: CommandRun
title: Check AM REST worker status
description: Running pgrep to verify if the worker process is active
resource: agentmemory://observation/obs_mu2efdi9_4aaf23bcfbe1
tags: ["process monitoring", "pgrep", "Node.js runtime", "commandrun"]
timestamp: 2026-09-15T08:17:24.507520+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260915_031704
importance: 3
confidence: 0.9
---
# Summary

The agent checked for the presence of the AM REST worker process using pgrep. The process was found running under PID 13725, confirming the worker is active.

## Facts
- The process 'dist/index.mjs' is running with PID 13725
- The command was executed via an SSH tunnel to 192.168.88.7

## Concepts
- process monitoring
- pgrep
- Node.js runtime

## Files
- `dist/index.mjs`

_Importance: 3 · Confidence: 0.9_
