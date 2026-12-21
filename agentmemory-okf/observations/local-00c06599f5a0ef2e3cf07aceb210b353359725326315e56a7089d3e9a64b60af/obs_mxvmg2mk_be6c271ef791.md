---
type: CommandRun
title: Inspected agentmemory-hooks scripts and mirror-okf.sh
description: Terminal command counted lines and listed directory contents
resource: agentmemory://observation/obs_mxvmg2mk_be6c271ef791
tags: ["shell scripts", "agentmemory hooks", "file inventory", "backup versions", "Python bridge", "cron execution", "commandrun"]
timestamp: 2026-12-20T09:06:20.108401+00:00
source: agentmemory
session_id: local-00c06599f5a0ef2e3cf07aceb210b353359725326315e56a7089d3e9a64b60af
importance: 2
confidence: 1
---
# Summary

A terminal command verified the line count and inventory of the agentmemory hooks directory. The listing shows multiple wrapper, session, cleanup, mirroring, backup, and Python bridge files. This provides a baseline for later edits or debugging of the hook setup.

## Facts
- /beta/ai/agentmemory-hooks/mirror-okf.sh has 255 lines and is 11265 bytes with permissions -rw-r--r-- owned by davec.
- Directory listing includes agentmemory-standalone.sh 2766 bytes, agentmemory-stop.sh 1505 bytes, #agentmemory-wrapper.sh# 4000 bytes, agentmemory-wrapper.sh 4052 bytes, agentmemory-wrapper.sh.bak 1972 bytes, cleanup-stale-sessions.sh 1781 bytes, mirror-okf-remote.sh 2691 bytes, mirror-okf.sh.bak-20261215-0515-pre33 6603 bytes, mirror-okf.sh.bak-20261215-getpaging 9396 bytes, mirror-okf.sh.orig-mini-local.bak 6601 bytes, okf-bridge.py 10898 bytes with mode -rw-------, session-end.sh 912 bytes, and session-start.sh 1035 bytes.
- The command exited with code 0 and no error message.
- The tool call is associated with cron task id cron:9dfd463ca7d0:788a990a126446d08ed71ee1f7db9eb2.

## Concepts
- shell scripts
- agentmemory hooks
- file inventory
- backup versions
- Python bridge
- cron execution

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`
- `/beta/ai/agentmemory-hooks/agentmemory-standalone.sh`
- `/beta/ai/agentmemory-hooks/agentmemory-stop.sh`
- `/beta/ai/agentmemory-hooks/#agentmemory-wrapper.sh#`
- `/beta/ai/agentmemory-hooks/agentmemory-wrapper.sh`
- `/beta/ai/agentmemory-hooks/agentmemory-wrapper.sh.bak`
- `/beta/ai/agentmemory-hooks/cleanup-stale-sessions.sh`
- `/beta/ai/agentmemory-hooks/mirror-okf-remote.sh`
- `/beta/ai/agentmemory-hooks/mirror-okf.sh.bak-20261215-0515-pre33`
- `/beta/ai/agentmemory-hooks/mirror-okf.sh.bak-20261215-getpaging`
- `/beta/ai/agentmemory-hooks/mirror-okf.sh.orig-mini-local.bak`
- `/beta/ai/agentmemory-hooks/okf-bridge.py`
- `/beta/ai/agentmemory-hooks/session-end.sh`
- `/beta/ai/agentmemory-hooks/session-start.sh`

_Importance: 2 · Confidence: 1_
