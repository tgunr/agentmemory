---
type: CommandRun
title: Nightly OKF index script launched in background
description: Cron-triggered background process
resource: agentmemory://observation/obs_my1dfyyo_49ab0e36ca68
tags: ["nightly index", "cron background process", "commandrun"]
timestamp: 2026-12-24T09:40:55.872366+00:00
source: agentmemory
session_id: local-a83385db4c0b240be9bf7038e88955c348bb8e294d96632f29ccfa7477665f5b
importance: 4
confidence: 1
---
# Summary

A cron job triggered the nightly OKF indexing script, which was launched as a background process. Because this is a one-shot cron runner, async completion notifications are unavailable, so the result must be collected by explicitly waiting on the process session.

## Facts
- Command: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Background process started successfully (session_id=proc_f7ca239206f6, pid=41765, exit_code=0)
- persist_on_release=true; notify_on_complete unavailable in this cron session
- Must block on result via process_manage(action='wait', session_id=proc_f7ca239206f6, timeout=120) since async completion is not delivered

## Concepts
- nightly index
- cron background process

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 4 · Confidence: 1_
