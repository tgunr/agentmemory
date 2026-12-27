---
type: CommandRun
title: AM REST worker health check on port 3111
description: Post-tool-call terminal observation verifying worker process and port listener
resource: agentmemory://observation/obs_my1beifq_9dfbdc411978
tags: ["process monitoring", "port listening", "REST worker health check", "pgrep", "ss socket statistics", "commandrun"]
timestamp: 2026-12-24T08:43:48.566959+00:00
source: agentmemory
session_id: local-27d30df62c15a304741e6a85d071a8f3c8ce1c184c40fdc349c20f92f3cdd8a4
importance: 5
confidence: 1
---
# Summary

A health-check command confirmed that the expected dist/index.mjs AM REST worker is not running as a matching process, but port 3111 is actively accepting connections through an "http" process (pid 2060549). This indicates a REST service is bound to the expected port even if not under the anticipated process name.

## Facts
- Command checked for dist/index.mjs process via pgrep and listener on port 3111 via ss
- pgrep found no dist/index.mjs worker process running
- Port 3111 is LISTEN on 0.0.0.0 by process "http" pid 2060549 fd 15
- Command exit code 0, duration 472 ms, status ok, no error

## Concepts
- process monitoring
- port listening
- REST worker health check
- pgrep
- ss socket statistics

## Files
- `dist/index.mjs`

_Importance: 5 · Confidence: 1_
