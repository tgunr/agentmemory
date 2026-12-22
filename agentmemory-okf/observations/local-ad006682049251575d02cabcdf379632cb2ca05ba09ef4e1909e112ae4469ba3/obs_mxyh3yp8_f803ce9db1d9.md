---
type: CommandRun
title: Hermes OKF mirror cron job exported 1583 sessions
description: Scheduled mirror script completed successfully via terminal
resource: agentmemory://observation/obs_mxyh3yp8_f803ce9db1d9
tags: ["cron job", "Hermes OKF mirror", "session export", "backup archive", "commandrun"]
timestamp: 2026-12-22T09:00:15.596843+00:00
source: agentmemory
session_id: local-ad006682049251575d02cabcdf379632cb2ca05ba09ef4e1909e112ae4469ba3
importance: 5
confidence: 1
---
# Summary

The Hermes OKF mirror cron job executed via terminal, successfully exporting 1583 sessions (121M) to the bundle directory and creating a dated tar.gz archive. The command completed with exit code 0 in approximately 6.7 seconds, indicating a routine successful backup run.

## Facts
- Command: /Users/davec/.hermes/scripts/hermes-okf-mirror.sh with 300s timeout
- Status: ok, exit code 0, no error
- Duration: 6678ms
- Exported 1583 sessions totaling 121M to /Users/davec/data/hermes-okf/bundle
- Archived to /Users/davec/data/hermes-okf/hermes-okf-20261222.tar.gz
- Task ID: cron:4b310d35c4fd:678bc2586db2437ab36e35f6fa29b853

## Concepts
- cron job
- Hermes OKF mirror
- session export
- backup archive

## Files
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/hermes-okf/hermes-okf-20261222.tar.gz`

_Importance: 5 · Confidence: 1_
