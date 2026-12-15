---
type: discovery
title: System Health and Service Status Check
description: Verifying AgentMemory process, port, and nightly indexing script
resource: agentmemory://observation/obs_mudtziry_43a2437d13d7
tags: ["service status monitoring", "launchd", "nightly indexing", "AgentMemory", "discovery"]
timestamp: 2026-09-23T08:18:26.635674+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260923_031759
importance: 3
confidence: 1
---
# Summary

The agent performed a diagnostic check to verify the operational status of the AgentMemory system. It confirmed that the launchd agent, the REST worker process, and the required network port (3111) are all active and functioning correctly.

## Facts
- Nightly script exists at /Users/davec/.hermes/scripts/nightly_okf_index.sh
- launchd agent 'com.github.agentmemory' is active (PID 854)
- Port 3111 is being listened to by PID 854 (iii)
- AM REST worker 'dist/index.mjs' is running (PID 1743)
- Recent nightly log shows 31 items indexed and 3113 skipped from 3144 total

## Concepts
- service status monitoring
- launchd
- nightly indexing
- AgentMemory

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `/Users/davec/data/consolidated-okf/nightly.log`

_Importance: 3 · Confidence: 1_
