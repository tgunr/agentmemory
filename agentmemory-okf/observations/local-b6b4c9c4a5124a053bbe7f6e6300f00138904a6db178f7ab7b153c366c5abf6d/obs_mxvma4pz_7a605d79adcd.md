---
type: CommandRun
title: Hermes OKF session export completed
description: Scheduled cron task exported and archived Hermes sessions
resource: agentmemory://observation/obs_mxvma4pz_7a605d79adcd
tags: ["Hermes sessions", "OKF mirror", "session export", "tar.gz archive", "cron backup", "commandrun"]
timestamp: 2026-12-20T09:01:42.887420+00:00
source: agentmemory
session_id: local-b6b4c9c4a5124a053bbe7f6e6300f00138904a6db178f7ab7b153c366c5abf6d
importance: 4
confidence: 1
---
# Summary

The command ran the Hermes OKF mirror script successfully, exporting 1495 sessions to the bundle directory and creating a timestamped tar.gz archive. It completed with exit code 0 and no error.

## Facts
- Ran bash /home/davec/.hermes/scripts/hermes-okf-mirror.sh with a 300 second timeout.
- Output reported OKF_MIRROR_OK at 2026-12-20T09:01:36Z with sessions=1495 and size=52M.
- Archive path /home/davec/data/okf/hermes/hermes-okf-20261220.tar.gz was created, and the command exited 0.

## Concepts
- Hermes sessions
- OKF mirror
- session export
- tar.gz archive
- cron backup

## Files
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/home/davec/data/okf/hermes/bundle`
- `/home/davec/data/okf/hermes/hermes-okf-20261220.tar.gz`

_Importance: 4 · Confidence: 1_
