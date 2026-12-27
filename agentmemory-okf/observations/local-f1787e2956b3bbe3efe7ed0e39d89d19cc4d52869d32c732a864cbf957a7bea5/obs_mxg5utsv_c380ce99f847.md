---
type: CommandRun
title: Time Machine sparsebundle band counts and freshness check over SSH
description: Verified backup sync state on 10.1.2.1 for pro and iMacM1 sparsebundles
resource: agentmemory://observation/obs_mxg5utsv_c380ce99f847
tags: ["Time Machine sparsebundle", "backup sync verification", "SSH remote diagnostics", "commandrun"]
timestamp: 2026-12-09T13:25:22.399251+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

SSH command checked Time Machine sparsebundle state on remote host 10.1.2.1. The iMacM1 backup shows no snapshot history and no new bands today, indicating it is stale or not actively backing up. The pro backup has 126 fresh bands today but lags dst (254 vs 710 bands), suggesting sync is in progress or incomplete.

## Facts
- iMacM1 sparsebundle has 0 <date> entries in SnapshotHistory.plist on both src and dst
- pro sparsebundle: src has 710 bands, dst has 254 bands
- iMacM1 sparsebundle: src has 1660 bands, dst has 977 bands
- pro src has 126 bands newer than 2026-12-09 06:45 (active today)
- iMacM1 src has 0 bands newer than 2026-12-09 07:00 (no new activity today)

## Concepts
- Time Machine sparsebundle
- backup sync verification
- SSH remote diagnostics

## Files
- `/tmpool/timemachine/pro.sparsebundle/bands`
- `/tank/backup/pro.sparsebundle/bands`
- `/tmpool/timemachine/iMacM1.sparsebundle/bands`
- `/tank/backup/iMacM1.sparsebundle/bands`

_Importance: 4 · Confidence: 1_
