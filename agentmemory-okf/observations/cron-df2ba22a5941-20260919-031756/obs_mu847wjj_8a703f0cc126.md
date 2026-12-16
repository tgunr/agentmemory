---
type: CommandRun
title: Check AM REST worker status
description: Verifying if the dist/index.mjs process is running via pgrep
resource: agentmemory://observation/obs_mu847wjj_8a703f0cc126
tags: ["process monitoring", "node.js runtime", "pgrep", "commandrun"]
timestamp: 2026-09-19T08:18:16.827022+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260919_031756
importance: 3
confidence: 0.9
---
# Summary

The agent executed a pgrep command to check for the running instance of the AM REST worker. The process was found running with PID 43308.

## Facts
- The command 'pgrep -fl dist/index.mjs' returned PID 43308
- The active process is 'node dist/index.mjs'

## Concepts
- process monitoring
- node.js runtime
- pgrep

## Files
- `dist/index.mjs`

_Importance: 3 · Confidence: 0.9_
