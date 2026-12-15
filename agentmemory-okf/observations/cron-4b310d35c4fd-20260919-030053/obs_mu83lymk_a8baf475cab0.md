---
type: CommandRun
title: Execute Hermes OKF mirror script
description: Running automated backup and export of Hermes sessions
resource: agentmemory://observation/obs_mu83lymk_a8baf475cab0
tags: ["data backup", "session mirroring", "automation script", "hermes-okf", "commandrun"]
timestamp: 2026-09-19T08:01:13.098078+00:00
source: agentmemory
session_id: cron_4b310d35c4fd_20260919_030053
importance: 3
confidence: 1
---
# Summary

The Hermes session mirroring script was executed successfully. It exported 1599 sessions to a bundle directory and created a compressed tarball archive for backup purposes.

## Facts
- Command: bash /Users/davec/.hermes/scripts/hermes-okf-mirror.sh
- Exported 1599 sessions totaling 118MB
- Export location: /Users/davec/data/hermes-okf/bundle
- Archive created: /Users/davec/data/hermes-okf/hermes-okf-20260919.tar.gz
- Status: OKF_MIRROR_OK

## Concepts
- data backup
- session mirroring
- automation script
- hermes-okf

## Files
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/hermes-okf/hermes-okf-20260919.tar.gz`

_Importance: 3 · Confidence: 1_
