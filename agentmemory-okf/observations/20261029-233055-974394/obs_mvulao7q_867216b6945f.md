---
type: CommandRun
title: Remote Hermes profile and launchd inspection on pro.local
description: SSH command checked Hermes profiles, launchd jobs, and database files
resource: agentmemory://observation/obs_mvulao7q_867216b6945f
tags: ["Hermes agent profiles", "launchd service management", "launchctl list", "SSH remote inspection", "database files", "kilo-auto/efficient model", "commandrun"]
timestamp: 2026-10-30T06:26:57.682558+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

A remote SSH command inspected the Hermes agent environment on pro.local. It found a single default profile using kilo-auto/efficient, an ai.hermes.gateway launchd job, and five database files in /Users/davec/.hermes. The command completed successfully, providing a baseline of profile, service, and database state.

## Facts
- The SSH command to pro.local completed with exit code 0.
- The Hermes profile list showed one profile named default using model kilo-auto/efficient, with gateway status running and alias/distribution shown as em dashes.
- launchctl list reported a line for ai.hermes.gateway with PID 10099 and status field -15.
- The output listed five database files under /Users/davec/.hermes: kanban.db, projects.db, shared-state.db, state.db, and verification_evidence.db.

## Concepts
- Hermes agent profiles
- launchd service management
- launchctl list
- SSH remote inspection
- database files
- kilo-auto/efficient model

## Files
- `/Users/davec/.hermes/kanban.db`
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/shared-state.db`
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/verification_evidence.db`

_Importance: 4 · Confidence: 1_
