---
type: CommandRun
title: launchd keepalive job stable at PID 48747; old PID 1288 dead
description: Checked launchd job state over 30s and verified keep-alive script process
resource: agentmemory://observation/obs_mt2xtbv0_bbb795f4d1bc
tags: ["launchd", "launchctl list", "keep-alive job", "SIGTERM exit status -15", "process supervision", "macOS service management", "commandrun"]
timestamp: 2026-08-21T12:40:25.929933+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 4
confidence: 1
---
# Summary

The keep-alive launchd job co.dododo.iMCP.keepalive is currently running as PID 48747 and remained stable across a 30-second observation window, indicating launchd did not need to respawn it. The previously referenced PID 1288 is dead, and the live process is the keep-imcp-alive.sh script under /Users/davec/.local/bin/. The recorded last exit status -15 shows the prior instance was terminated by SIGTERM, consistent with a launchd stop/restart rather than a crash.

## Facts
- launchctl list | grep -i keepalive returns: PID 48747, last exit status -15 (SIGTERM), label co.dododo.iMCP.keepalive
- State unchanged after a 30-second sleep, so no restart occurred during the wait window
- Old PID 1288 is gone ("1288 still dead")
- PID 48747 is running /bin/bash /Users/davec/.local/bin/keep-imcp-alive.sh (PPID 1, started 7:38AM, low CPU/mem)
- Command exit code 0

## Concepts
- launchd
- launchctl list
- keep-alive job
- SIGTERM exit status -15
- process supervision
- macOS service management

## Files
- `/Users/davec/.local/bin/keep-imcp-alive.sh`

_Importance: 4 · Confidence: 1_
