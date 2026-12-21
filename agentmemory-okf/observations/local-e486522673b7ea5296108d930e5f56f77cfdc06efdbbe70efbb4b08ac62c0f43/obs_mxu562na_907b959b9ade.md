---
type: CommandRun
title: Edited hermes cron job for OKF mirror script
description: Ran terminal command via hermes cron edit
resource: agentmemory://observation/obs_mxu562na_907b959b9ade
tags: ["cron job scheduling", "hermes CLI", "mirror-okf.sh", "AgentMemory REST service", "commandrun"]
timestamp: 2026-12-19T08:14:53.926065+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

The agent edited an existing hermes cron job (9dfd463ca7d0) named agentmemory-okf-mirror to run the OKF mirror script daily at 3 AM. The command succeeded with exit code 0 after user approval. The script reports statuses such as COMMITTED_AND_PUSHED, NO_CHANGES, or EXPORT_FAILED/BRIDGE_FAILED if the AgentMemory REST service on :3111 is down.

## Facts
- Tool: terminal, command: hermes cron edit 9dfd463ca7d0
- Cron job ID: 9dfd463ca7d0, Name: agentmemory-okf-mirror
- Schedule: 0 3 * * * (daily at 03:00), Workdir: /home/davec
- Command runs bash /beta/ai/agentmemory-hooks/mirror-okf.sh and reports status verbatim
- Exit code: 0, status: ok, duration: 34202 ms
- Required user approval to restart system service; was approved

## Concepts
- cron job scheduling
- hermes CLI
- mirror-okf.sh
- AgentMemory REST service

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`
- `/home/davec`

_Importance: 5 · Confidence: 1_
