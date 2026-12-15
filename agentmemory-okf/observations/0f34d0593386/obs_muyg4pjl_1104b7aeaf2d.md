---
type: decision
title: Update Hermes Integration Pitfalls documentation
description: Adding detailed troubleshooting for port conflicts and registry corruption
resource: agentmemory://observation/obs_muyg4pjl_1104b7aeaf2d
tags: ["port conflict troubleshooting", "registry corruption", "zombie processes", "PID management", "launchd service debugging", "decision"]
timestamp: 2026-10-07T18:33:43.757111+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 7
confidence: 1
---
# Summary

The documentation for the agentmemory-hermes-integration was patched to include critical troubleshooting steps for port-in-use crash loops and registry poisoning. It provides specific diagnostic signatures (404 vs empty registry) and a safe recovery procedure using exact-PID kills via shell scripts.

## Facts
- Port 3111 crash-loops occur when an orphaned 'iii --config' process holds the port, not the launchd job.
- Registry corruption leads to 404 errors on /agentmemory/* while iii worker list shows no workers.
- Stale PID files in ~/.agentmemory/worker.pid, iii-engine.pid, and agentmemory-service.pid cause binding failures.
- Fix requires exact-PID kills (pgrep -x) rather than pkill -f to avoid self-matching shell arguments.
- Successful recovery verification requires checking the 'Worker registered' log and session counts at /agentmemory/sessions.

## Concepts
- port conflict troubleshooting
- registry corruption
- zombie processes
- PID management
- launchd service debugging

_Importance: 7 · Confidence: 1_
