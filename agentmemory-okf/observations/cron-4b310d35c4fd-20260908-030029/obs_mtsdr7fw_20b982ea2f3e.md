---
type: CommandRun
title: Run Hermes OKF Mirror Script
description: Execute backup and export of Hermes sessions
resource: agentmemory://observation/obs_mtsdr7fw_20b982ea2f3e
tags: ["data backup", "session mirroring", "Hermes", "commandrun"]
timestamp: 2026-09-08T08:00:55.144757+00:00
source: agentmemory
session_id: cron_4b310d35c4fd_20260908_030029
importance: 4
confidence: 1
---
# Summary

The user executed a shell script to mirror Hermes sessions. The operation successfully exported the session bundle and created a compressed archive for storage.

## Facts
- Command executed: bash /Users/davec/.hermes/scripts/hermes-okf-mirror.sh
- Exported 1281 sessions totaling 105M to /Users/davec/data/hermes-okf/bundle
- Archive created at /Users/davec/data/hermes-okf/hermes-okf-20260908.tar.gz
- Exit code 0 (success)

## Concepts
- data backup
- session mirroring
- Hermes

## Files
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/hermes-okf/hermes-okf-20260908.tar.gz`

_Importance: 4 · Confidence: 1_
