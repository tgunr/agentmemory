---
type: CommandRun
title: Hermes OKF mirror backup completed successfully
description: Cron task exported 1496 Hermes sessions (51M) to archive
resource: agentmemory://observation/obs_mxx1pq0p_af95344fe4e3
tags: ["Hermes sessions backup", "OKF mirror", "cron scheduled task", "tar.gz archive", "commandrun"]
timestamp: 2026-12-21T09:01:30.745603+00:00
source: agentmemory
session_id: local-dbd3980ff0c59f6a9405496e45f351f3a6cff4e44422b31cd869aeec9efdd53c
importance: 5
confidence: 1
---
# Summary

A scheduled Hermes mirror job ran the okf-mirror script, exporting 1496 sessions totaling 51MB to a tar.gz archive in /home/davec/data/okf/hermes/. The command completed successfully with exit code 0 after about 15 seconds.

## Facts
- Ran bash /home/davec/.hermes/scripts/hermes-okf-mirror.sh with 300s timeout
- Export succeeded: OKF_MIRROR_OK at 2026-12-21T09:01:25Z, sessions=1496, size=51M
- Archive created at /home/davec/data/okf/hermes/hermes-okf-20261221.tar.gz
- Exit code 0, no error; duration 14693ms
- Task ID: cron:4b310d35c4fd:02688b5c73de412da1c5afbab5832635

## Concepts
- Hermes sessions backup
- OKF mirror
- cron scheduled task
- tar.gz archive

## Files
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/home/davec/data/okf/hermes/hermes-okf-20261221.tar.gz`

_Importance: 5 · Confidence: 1_
