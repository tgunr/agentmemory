---
type: FileRead
title: Cron job agentmemory-okf-mirror failed on inference drift
description: Scheduled OKF mirror run was skipped before executing okf_mirror.sh
resource: agentmemory://observation/obs_mt5jksf0_943d59199ed6
tags: ["cron job", "OKF mirror", "inference config drift", "model pinning", "AgentMemory REST API", "launchctl", "fileread"]
timestamp: 2026-08-23T08:25:11.018493+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

A read of the cron output showed the OKF mirror job was skipped before its script could run because the global inference model changed and the scheduled job was not pinned. This matters because the workflow remains inactive until the model configuration is explicitly pinned or restored, so the mirror is not being executed or reported.

## Facts
- Cron job ID 9dfd463ca7d0 named agentmemory-okf-mirror failed at 2026-08-22 03:00:49 with schedule 0 3 * * *.
- Error: RuntimeError [drift_skip:silent] skipped the job to prevent unintended spend because the global inference config drifted since job creation from model 'tencent/hy3:free' to 'upstage/solar-pro4:free', and the job is unpinned.
- No inference call was made; the job stays skipped until the config is pinned or restored, the alert is sent once, and the report references issue #44585.
- The job prompt instructed running bash /Volumes/AI/Servers/agentmemory-kilo-hooks/okf_mirror.sh and reporting stdout verbatim as COMMITTED_AND_PUSHED, COMMITTED_LOCAL_ONLY, NO_CHANGES, PARENT_POINTER_BUMPED, or an EXPORT_FAILED/BRIDGE_FAILED line.
- If EXPORT_FAILED or BRIDGE_FAILED occurs, surface the error because the AgentMemory REST service on :3111 is likely down and can be restarted with launchctl unload/load ~/Library/LaunchAgents/com.github.agentmemory.plist.
- The prompt prohibited editing code and required only running the script and reporting the result.

## Concepts
- cron job
- OKF mirror
- inference config drift
- model pinning
- AgentMemory REST API
- launchctl

## Files
- `/Users/davec/.hermes/cron/output/9dfd463ca7d0/2026-08-22_03-00-49.md`

_Importance: 5 · Confidence: 1_
