---
type: CommandRun
title: Run Hermes OKF Mirror Script
description: Executing backup script for Hermes sessions
resource: agentmemory://observation/obs_mtwo1zy6_b06666a5dbd2
tags: ["data backup", "session mirroring", "shell scripting", "commandrun"]
timestamp: 2026-09-11T08:00:19.516799+00:00
source: agentmemory
session_id: cron_4b310d35c4fd_20260911_030003
importance: 3
confidence: 1
---
# Summary

The user ran a custom shell script to mirror and archive Hermes sessions. The process completed successfully, generating a compressed tarball of the session data.

## Facts
- Command executed: /Users/davec/.hermes/scripts/hermes-okf-mirror.sh
- Exported 1449 sessions totaling 107M
- Destination directory: /Users/davec/data/hermes-okf/bundle
- Archive created: /Users/davec/data/hermes-okf/hermes-okf-20260911.tar.gz

## Concepts
- data backup
- session mirroring
- shell scripting

## Files
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/hermes-okf/hermes-okf-20260911.tar.gz`
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 3 · Confidence: 1_
