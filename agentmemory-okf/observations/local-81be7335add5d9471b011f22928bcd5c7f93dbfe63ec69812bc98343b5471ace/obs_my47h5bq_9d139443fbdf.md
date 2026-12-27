---
type: CommandRun
title: Checked AM REST worker status on port 3111
description: Post-tool hook output from terminal status check
resource: agentmemory://observation/obs_my47h5bq_9d139443fbdf
tags: ["port listener check", "process monitoring", "lsof", "pgrep", "AM REST worker", "commandrun"]
timestamp: 2026-12-26T09:17:11.606333+00:00
source: agentmemory
session_id: local-81be7335add5d9471b011f22928bcd5c7f93dbfe63ec69812bc98343b5471ace
importance: 4
confidence: 1
---
# Summary

A terminal command checked whether the AM REST worker (dist/index.mjs) was running and whether anything listened on port 3111. Only an ssh process was found listening on 127.0.0.1:3111; the AM REST worker process was not running.

## Facts
- Command: lsof -nP -iTCP:3111 -sTCP:LISTEN; pgrep -fl 'dist/index.mjs' || echo "AM REST worker NOT RUNNING"
- ssh process PID 12326 (user davec) is listening on TCP 127.0.0.1:3111
- No dist/index.mjs process found; "AM REST worker NOT RUNNING" was printed
- Exit code: 0, duration: 844 ms, task_id: cron:df2ba22a5941:207e61a4b49b49dca438600b0ffe7eb7

## Concepts
- port listener check
- process monitoring
- lsof
- pgrep
- AM REST worker

_Importance: 4 · Confidence: 1_
