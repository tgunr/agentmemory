---
type: CommandRun
title: Run Hermes OKF mirror script
description: Execution of session export and archival script
resource: agentmemory://observation/obs_mty3ifxh_c16def71f2b3
tags: ["session export", "data archiving", "Hermes OKF", "commandrun"]
timestamp: 2026-09-12T08:00:47.139437+00:00
source: agentmemory
session_id: cron_4b310d35c4fd_20260912_030030
importance: 4
confidence: 1
---
# Summary

The Hermes OKF mirror script was executed to export and archive Hermes sessions. The operation completed successfully, creating a compressed tarball of the session data for backup or migration purposes.

## Facts
- Script executed: /Users/davec/.hermes/scripts/hermes-okf-mirror.sh
- Exported 1504 sessions totaling 107MB
- Export destination: /Users/davec/data/hermes-okf/bundle
- Archive created: /Users/davec/data/hermes-okf/hermes-okf-20260912.tar.gz

## Concepts
- session export
- data archiving
- Hermes OKF

## Files
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/hermes-okf/hermes-okf-20260912.tar.gz`
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 4 · Confidence: 1_
