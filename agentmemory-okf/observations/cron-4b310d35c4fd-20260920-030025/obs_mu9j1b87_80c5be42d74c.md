---
type: CommandRun
title: Run Hermes OKF Mirror Script
description: Executing shell script to export and archive Hermes sessions
resource: agentmemory://observation/obs_mu9j1b87_80c5be42d74c
tags: ["data backup", "session export", "shell scripting", "Hermes OKF", "commandrun"]
timestamp: 2026-09-20T08:00:49.686478+00:00
source: agentmemory
session_id: cron_4b310d35c4fd_20260920_030025
importance: 3
confidence: 1
---
# Summary

The Hermes OKF mirror script was executed successfully to export session data. The data was bundled and a compressed tarball archive was created for backup purposes.

## Facts
- Command executed: /Users/davec/.hermes/scripts/hermes-okf-mirror.sh
- Export destination: /Users/davec/data/hermes-okf/bundle
- Exported 1604 sessions totaling 120M
- Archive created at: /Users/davec/data/hermes-okf/hermes-okf-20260920.tar.gz
- Exit code: 0 (Success)

## Concepts
- data backup
- session export
- shell scripting
- Hermes OKF

## Files
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/hermes-okf/hermes-okf-20260920.tar.gz`
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 3 · Confidence: 1_
