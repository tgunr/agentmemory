---
type: CommandRun
title: Run Hermes OKF Mirror Script
description: Executing session export and archival script
resource: agentmemory://observation/obs_mto65jds_8bd9d7f6659f
tags: ["data archival", "session export", "hermes-okf", "commandrun"]
timestamp: 2026-09-05T09:17:02.174585+00:00
source: agentmemory
session_id: cron_4b310d35c4fd_20260905_041650
importance: 3
confidence: 1
---
# Summary

The user ran a maintenance script to export and archive Hermes sessions. The operation completed successfully, creating a compressed tarball of the session data.

## Facts
- Command executed: bash /Users/davec/.hermes/scripts/hermes-okf-mirror.sh
- Exported 1107 sessions totaling 101M to /Users/davec/data/hermes-okf/bundle
- Archived bundle to /Users/davec/data/hermes-okf/hermes-okf-20260905.tar.gz
- Status: OKF_MIRROR_OK

## Concepts
- data archival
- session export
- hermes-okf

## Files
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/hermes-okf/hermes-okf-20260905.tar.gz`

_Importance: 3 · Confidence: 1_
