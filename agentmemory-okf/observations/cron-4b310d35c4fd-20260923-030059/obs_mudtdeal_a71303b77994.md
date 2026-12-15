---
type: CommandRun
title: Execute Hermes OKF Mirror Script
description: Running automated session export and archival script
resource: agentmemory://observation/obs_mudtdeal_a71303b77994
tags: ["session mirroring", "data archival", "hermes-okf", "commandrun"]
timestamp: 2026-09-23T08:01:14.396039+00:00
source: agentmemory
session_id: cron_4b310d35c4fd_20260923_030059
importance: 3
confidence: 1
---
# Summary

The user ran a maintenance script to mirror Hermes sessions. The operation completed successfully, exporting 1638 sessions and creating a compressed tarball archive.

## Facts
- Command executed: bash /Users/davec/.hermes/scripts/hermes-okf-mirror.sh
- Export destination: /Users/davec/data/hermes-okf/bundle
- Sessions exported: 1638
- Total size: 130M
- Archive created: /Users/davec/data/hermes-okf/hermes-okf-20260923.tar.gz

## Concepts
- session mirroring
- data archival
- hermes-okf

## Files
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/hermes-okf/hermes-okf-20260923.tar.gz`

_Importance: 3 · Confidence: 1_
