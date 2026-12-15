---
type: CommandRun
title: Run Hermes OKF Mirror Script
description: Executing maintenance script to export and archive Hermes sessions
resource: agentmemory://observation/obs_mx31f6dt_ad759c3721bb
tags: ["data mirroring", "session export", "shell scripting", "data archiving", "commandrun"]
timestamp: 2026-11-30T09:00:13.457607+00:00
source: agentmemory
session_id: local-dd0dfcda8cdb4532b694fa051d72f09666522d15d1d5a0705cd890c219804ed1
importance: 3
confidence: 1
---
# Summary

The Hermes session mirroring script was executed successfully via terminal. It exported a large batch of sessions and created a compressed tarball archive for backup purposes.

## Facts
- Command executed: /Users/davec/.hermes/scripts/hermes-okf-mirror.sh
- Exported 2439 sessions totaling 212M to /Users/davec/data/hermes-okf/bundle
- Archive created at /Users/davec/data/hermes-okf/hermes-okf-20261130.tar.gz
- Exit code: 0

## Concepts
- data mirroring
- session export
- shell scripting
- data archiving

## Files
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/hermes-okf/hermes-okf-20261130.tar.gz`

_Importance: 3 · Confidence: 1_
