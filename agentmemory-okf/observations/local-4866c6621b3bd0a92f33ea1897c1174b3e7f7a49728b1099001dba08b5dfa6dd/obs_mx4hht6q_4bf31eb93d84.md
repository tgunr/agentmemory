---
type: CommandRun
title: Run nightly OKF index script
description: Execution of nightly_okf_index.sh via process_manage
resource: agentmemory://observation/obs_mx4hht6q_4bf31eb93d84
tags: ["nightly cron job", "SSH tunneling", "OKF indexing", "bash scripting", "commandrun"]
timestamp: 2026-12-01T09:17:56.354810+00:00
source: agentmemory
session_id: local-4866c6621b3bd0a92f33ea1897c1174b3e7f7a49728b1099001dba08b5dfa6dd
importance: 4
confidence: 1
---
# Summary

The nightly OKF indexing script was executed successfully. The process included setting up an SSH tunnel to pve.local for connectivity, which was tracked via a PID file.

## Facts
- Command executed: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Exit code: 0 (success)
- An SSH tunnel was established: localhost:22222 -> davec@pve.local:22223
- Tunnel PID saved to /Users/davec/.boomerang/tunnel.pid
- Environment: macOS 27.0 (Build 26A428)

## Concepts
- nightly cron job
- SSH tunneling
- OKF indexing
- bash scripting

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `/Users/davec/.boomerang/tunnel.pid`

_Importance: 4 · Confidence: 1_
