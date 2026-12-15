---
type: CommandRun
title: Execute Hermes session mirror script
description: Running hermes-okf-mirror.sh to export and archive sessions
resource: agentmemory://observation/obs_mwunou1s_b182882ac6f9
tags: ["data mirroring", "session export", "cron job", "shell scripting", "commandrun"]
timestamp: 2026-11-24T12:13:40.000011+00:00
source: agentmemory
session_id: local-c52cc72879b91f1589e66d416c49efa430e3e2f604ae7532a89e12c6571ecddf
importance: 3
confidence: 1
---
# Summary

The user ran a maintenance script to mirror Hermes sessions. The process successfully aggregated 2376 sessions into a compressed tarball, ensuring data persistence for the OKF mirror.

## Facts
- Command executed: /Users/davec/.hermes/scripts/hermes-okf-mirror.sh
- Exported 2376 sessions totaling 210M to /Users/davec/data/hermes-okf/bundle
- Archive created at /Users/davec/data/hermes-okf/hermes-okf-20261124.tar.gz
- Exit code 0 (success) despite a minor tar warning regarding a missing file during read

## Concepts
- data mirroring
- session export
- cron job
- shell scripting

## Files
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/hermes-okf/hermes-okf-20261124.tar.gz`

_Importance: 3 · Confidence: 1_
