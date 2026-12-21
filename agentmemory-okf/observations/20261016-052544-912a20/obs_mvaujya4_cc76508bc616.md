---
type: CommandRun
title: Timed ssh-add --apple-load-keychain and setup_tunnel.sh startup
description: Benchmarking SSH keychain load and tunnel script latency
resource: agentmemory://observation/obs_mvaujya4_cc76508bc616
tags: ["ssh-add keychain integration", "SSH tunnel lifecycle", "startup latency benchmarking", "macOS keychain SSH identity loading", "commandrun"]
timestamp: 2026-10-16T10:50:43.657053+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 3
confidence: 1
---
# Summary

The agent measured wall-clock runtime of two startup steps: loading SSH identities from the macOS keychain (instant, 7ms, but no identities were present) and starting the Boomerang SSH tunnel (34ms, no-op because tunnel PID 75074 was already running). Both operations are effectively negligible in latency, so startup cost is not dominated by these steps.

## Facts
- ssh-add --apple-load-keychain completed in real 0m0.007s (user 0.003s, sys 0.006s) and reported "No identity found in the keychain."
- /Users/davec/.boomerang/setup_tunnel.sh start pve.local davec completed in real 0m0.034s (user 0.010s, sys 0.026s)
- Tunnel was already running: both script output and warning stated "Tunnel is already running" with existing PID 75074
- Both commands were piped through tail (-3 and -5 lines respectively) and exited with exit_code 0
- Target host is pve.local and the user is davec

## Concepts
- ssh-add keychain integration
- SSH tunnel lifecycle
- startup latency benchmarking
- macOS keychain SSH identity loading

## Files
- `/Users/davec/.boomerang/setup_tunnel.sh`

_Importance: 3 · Confidence: 1_
