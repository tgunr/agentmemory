---
type: CommandRun
title: Grep for SIGUSR1 signal handling in gateway files
description: Searched run.py, run_shutdown.py, restart_notice.py for SIGUSR1 usage
resource: agentmemory://observation/obs_mxyf7ibw_5e28ef29ff9e
tags: ["SIGUSR1 signal handler", "graceful restart", "drain-aware service restart", "in-band restart", "Windows stop+start fallback", "commandrun"]
timestamp: 2026-12-22T08:07:01.772273+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal grep searched three gateway Python files for SIGUSR1 references. Results confirm run.py implements a SIGUSR1 handler that triggers a graceful, drain-aware service restart, while restart_notice.py documents that SIGUSR1/pause-for-update triggers in-band restarts, with Windows falling back to stop+start due to lacking SIGUSR1 support.

## Facts
- Command: grep -n "SIGUSR1" run.py run_shutdown.py restart_notice.py | head -30
- run.py:4479 contains docstring "Build the SIGUSR1 handler: log what the signal means, then the drain-aware service restart."
- run.py:4484 logs "SIGUSR1 received (systemctl reload / hermes gateway restart): performing a graceful"
- restart_notice.py:3-4 states gateway writes restart notice only for in-band restarts (SIGUSR1 / pause-for-update)
- restart_notice.py:4 notes Windows uses stop+start since it has no SIGUSR1, otherwise indistinguishable
- Exit code 0, duration 135ms, no errors

## Concepts
- SIGUSR1 signal handler
- graceful restart
- drain-aware service restart
- in-band restart
- Windows stop+start fallback

## Files
- `/home/davec/.hermes/hermes-agent/gateway/run.py`
- `/home/davec/.hermes/hermes-agent/gateway/run_shutdown.py`
- `/home/davec/.hermes/hermes-agent/gateway/restart_notice.py`

_Importance: 5 · Confidence: 1_
