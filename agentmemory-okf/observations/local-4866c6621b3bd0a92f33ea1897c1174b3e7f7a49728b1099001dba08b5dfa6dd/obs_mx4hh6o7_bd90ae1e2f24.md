---
type: CommandRun
title: System Diagnostic: Nightly Indexing and Worker Status
description: Checking script existence, logs, running processes, and port binding
resource: agentmemory://observation/obs_mx4hh6o7_bd90ae1e2f24
tags: ["system diagnostics", "process monitoring", "launchd", "nightly indexing", "commandrun"]
timestamp: 2026-12-01T09:17:27.175841+00:00
source: agentmemory
session_id: local-4866c6621b3bd0a92f33ea1897c1174b3e7f7a49728b1099001dba08b5dfa6dd
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command string to verify the state of the nightly OKF indexing system. The output confirms that the necessary scripts and logs are present, the index worker is running, and the agentmemory launchd service is active.

## Facts
- Script /Users/davec/.hermes/scripts/nightly_okf_index.sh exists and is executable
- Log file /Users/davec/data/consolidated-okf/nightly.log was last updated Nov 30 03:17
- Worker process 'dist/index.mjs' is running with PID 5931
- Port 3111 is occupied by PID 4679 (iii)
- launchd agent 'com.github.agentmemory' is active with PID 4679

## Concepts
- system diagnostics
- process monitoring
- launchd
- nightly indexing

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `/Users/davec/data/consolidated-okf/nightly.log`

_Importance: 3 · Confidence: 1_
