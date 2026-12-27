---
type: CommandRun
title: Listed 4 scheduled cron jobs
description: Hermes cron inventory includes audit and OKF mirror tasks
resource: agentmemory://observation/obs_mt5jjpdx_425be126867d
tags: ["cron scheduling", "OKF mirror", "agentmemory", "BlueBubbles delivery", "commandrun"]
timestamp: 2026-08-23T08:24:20.804099+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 2
confidence: 1
---
# Summary

The cronjob list shows four enabled recurring jobs: a daily unfinished-session audit, two nightly OKF mirrors, and a nightly OKF-to-AgentMemory consolidation. One mirror last failed with status error, while the conversation mirror completed firing but had a BlueBubbles delivery error.

## Facts
- 4 enabled cron jobs returned with state scheduled
- Daily Unfinished-Session Audit (6be6f050b670): script unfinished_session_audit.py, schedule 0 2 * * *, last status ok
- agentmemory-okf-mirror (9dfd463ca7d0): runs /Volumes/AI/Servers/agentmemory-kilo-hooks/okf_mirror.sh at 0 3 * * *, last status error
- hermes-conversations-okf-mirror (4b310d35c4fd): runs /Users/davec/.hermes/scripts/hermes-okf-mirror.sh at 0 3 * * *, last status ok, delivery error to BlueBubbles target +19364420811
- nightly-okf-index (df2ba22a5941): skill kilo-agentmemory-integration, schedule 17 3 * * *, last status ok

## Concepts
- cron scheduling
- OKF mirror
- agentmemory
- BlueBubbles delivery

## Files
- `/Volumes/AI/Servers/agentmemory-kilo-hooks/okf_mirror.sh`
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 2 · Confidence: 1_
