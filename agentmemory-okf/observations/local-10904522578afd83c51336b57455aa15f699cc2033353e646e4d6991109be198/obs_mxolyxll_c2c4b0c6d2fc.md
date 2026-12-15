---
type: discovery
title: Inspect Hermes Cron Jobs and OKF Mirroring Status
description: Reviewing scheduled maintenance tasks and their execution history
resource: agentmemory://observation/obs_mxolyxll_c2c4b0c6d2fc
tags: ["cron jobs", "OKF mirroring", "AgentMemory REST service", "nightly maintenance", "discovery"]
timestamp: 2026-12-15T11:18:37.209430+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

I inspected the Hermes cron configuration to diagnose recent task failures. Multiple OKF-related mirroring and indexing jobs are reporting errors, potentially linked to the AgentMemory REST service or the specific shell scripts being executed.

## Facts
- The job 'agentmemory-okf-mirror' (9dfd463ca7d0) failed during its last run on 2026-12-15.
- The 'agentmemory-okf-mirror' job executes `bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh`.
- Failure in AgentMemory mirroring may indicate the REST service on port 3111 is down.
- The job 'hermes-conversations-okf-mirror' (4b310d35c4fd) also shows a recent error status.
- The job 'nightly-okf-index' (df2ba22a5941) is responsible for consolidating OKF to AgentMemory.

## Concepts
- cron jobs
- OKF mirroring
- AgentMemory REST service
- nightly maintenance

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/scripts/nightly_okf_index.sh`
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 5 · Confidence: 1_
