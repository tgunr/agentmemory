---
type: CommandRun
title: List /Volumes/AI/agentmemory-hooks and check for /tmp/okf-export files
description: Routine directory inspection
resource: agentmemory://observation/obs_mu73jsno_401ac0a18b48
tags: ["agentmemory hooks", "OKF mirror scripts", "commandrun"]
timestamp: 2026-09-18T15:11:45.870784+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 2
confidence: 1
---
# Summary

A shell listing checked for leftover /tmp/okf-export artifacts (none found) and enumerated the agentmemory-hooks directory. The hook scripts include wrapper, standalone, stop, cleanup, and OKF mirror variants, indicating the environment's memory-sync tooling.

## Facts
- No /tmp/okf-export-* files exist (glob matched nothing)
- /Volumes/AI/agentmemory-hooks/ is owned by davec with mode 700
- Directory contains agentmemory-standalone.sh, agentmemory-stop.sh, agentmemory-wrapper.sh (plus .bak and emacs backup #...#), cleanup-stale-sessions.sh, mirror-okf-remote.sh, mirror-okf.sh (plus .orig-mini-local.bak)
- mirror-okf.sh is 6603 bytes, modified Sep 18 08:49; mirror-okf-remote.sh is 2691 bytes, modified Sep 18 08:45

## Concepts
- agentmemory hooks
- OKF mirror scripts

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Volumes/AI/agentmemory-hooks/mirror-okf-remote.sh`
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`

_Importance: 2 · Confidence: 1_
