---
type: CommandRun
title: Verify agentmemory worker status
description: Checking process, port, and script existence
resource: agentmemory://observation/obs_mxirwgp4_aaf982b88d9a
tags: ["process monitoring", "network port listening", "launchctl", "pgrep", "lsof", "commandrun"]
timestamp: 2026-12-11T09:18:02.632343+00:00
source: agentmemory
session_id: local-9a6e46a94b242c0bfa590ab23c71ad586cc9531ee659cffb87879cbb04f7d580
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command chain to verify if the agentmemory worker and its associated services are running. The results confirm the process is active, the network port is open, and the target script is present.

## Facts
- agentmemory process (com.github.agentmemory) is running with PID 1971
- Node process 'dist/index.mjs' is active with PID 7014
- TCP port 3111 is being listened to by PID 1971
- The nightly indexing script exists at /Users/davec/.hermes/scripts/nightly_okf_index.sh

## Concepts
- process monitoring
- network port listening
- launchctl
- pgrep
- lsof

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 3 · Confidence: 1_
