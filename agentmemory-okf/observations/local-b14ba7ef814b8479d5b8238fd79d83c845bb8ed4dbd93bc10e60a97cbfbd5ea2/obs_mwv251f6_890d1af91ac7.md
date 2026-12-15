---
type: CommandRun
title: Terminal command terminated by SIGTERM
description: Execution of a sleep and process check command failed
resource: agentmemory://observation/obs_mwv251f6_890d1af91ac7
tags: ["SIGTERM", "process monitoring", "command timeout", "commandrun"]
timestamp: 2026-11-24T18:58:10.674706+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

A terminal command intended to monitor a compression process was interrupted by a SIGTERM signal. The command failed to complete its execution, resulting in an exit code of -15.

## Facts
- Command executed: sleep 180; pgrep -f 'compression.*--retry' >/dev/null && echo "still running" || echo "done"
- Exit code: -15 (SIGTERM)
- Duration: 25008 ms
- The command was terminated by a signal, likely due to a timeout or external shutdown request

## Concepts
- SIGTERM
- process monitoring
- command timeout

_Importance: 3 · Confidence: 1_
