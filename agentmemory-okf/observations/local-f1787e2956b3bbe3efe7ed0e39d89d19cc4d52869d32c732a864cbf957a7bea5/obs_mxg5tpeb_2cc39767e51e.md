---
type: CommandRun
title: Time Machine sparsebundle verification: src/dst snapshot counts match
description: SSH to root@10.1.2.1 comparing /tank/backup and /tmpool/timemachine pro.sparsebundle
resource: agentmemory://observation/obs_mxg5tpeb_2cc39767e51e
tags: ["Time Machine sparsebundle", "snapshot history verification", "commandrun"]
timestamp: 2026-12-09T13:24:30.035116+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

Verified snapshot history counts between source and destination sparsebundles are equal (28 entries each), indicating consistent snapshot metadata. Results.plist is absent/empty on destination and no mapped files exist, while band files are present.

## Facts
- DST SnapshotHistory.plist has 28 date entries
- SRC SnapshotHistory.plist has 28 date entries (counts match)
- DST Results.plist produced no output (missing or empty)
- DST mapped/ directory is empty
- DST bands/ contains files including "0" and "16"

## Concepts
- Time Machine sparsebundle
- snapshot history verification

## Files
- `/tank/backup/pro.sparsebundle/com.apple.TimeMachine.SnapshotHistory.plist`
- `/tmpool/timemachine/pro.sparsebundle/com.apple.TimeMachine.SnapshotHistory.plist`

_Importance: 5 · Confidence: 1_
