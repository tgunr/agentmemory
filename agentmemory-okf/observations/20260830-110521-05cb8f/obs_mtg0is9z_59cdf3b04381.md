---
type: CommandRun
title: AM service status check via pgrep and lsof
description: Verified dist/index.mjs process and ports 3111/3113 on localhost
resource: agentmemory://observation/obs_mtg0is9z_59cdf3b04381
tags: ["process monitoring", "port checking", "pgrep", "lsof", "commandrun"]
timestamp: 2026-08-30T16:17:13.123053+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 3
confidence: 1
---
# Summary

Ran a diagnostic shell command to check whether the AM (Agent Memory) service is running. The output confirms dist/index.mjs is active as PID 18438 and bound to port 3113 (cs-auth-svr), while port 3111 is occupied by an unrelated process. A separate hermes-agent watchdog process is also supervising agentmemory/dist/standalone.mjs.

## Facts
- PID 18438 is running "node dist/index.mjs"
- PID 18438 (node) is listening on TCP localhost:cs-auth-svr, corresponding to port 3113
- Port 3111 (wsynch) has PID 17629 (command "iii") listening, not the AM service
- agentmemory watchdog (mcp_stdio_watchdog.py, PID 1676) is running with agentmemory/dist/standalone.mjs
- Command exit code was 0 with no errors

## Concepts
- process monitoring
- port checking
- pgrep
- lsof

## Files
- `dist/index.mjs`
- `agentmemory/dist/standalone.mjs`

_Importance: 3 · Confidence: 1_
