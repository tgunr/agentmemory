---
type: CommandRun
title: Inspect Time Machine sparsebundle MachineID plists and immutable dir
description: SSH to 10.1.2.1 checking UUID keys across three sparsebundles
resource: agentmemory://observation/obs_mxg5r6xn_a966d82b8965
tags: ["Time Machine sparsebundle", "MachineID.plist UUID", "NAS backup storage", "commandrun"]
timestamp: 2026-12-09T13:22:32.795570+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

An SSH inspection searched three Time Machine sparsebundles for host/machine UUID keys but returned no UUID strings, while listing the pro.sparsebundle directory. The presence of a MachineID.plist.tmp file alongside the original indicates a pending or interrupted edit of the MachineID plist.

## Facts
- Command SSHed to root@10.1.2.1 and grepped hostUUID/uuid/machineUUID/MachineUUID keys in three MachineID.plist files: /tmpool/timemachine/pro.sparsebundle, /tank/backup/pro.sparsebundle, /tank/backup/iMacM1.sparsebundle
- The grep returned no matching string lines (no UUID values printed before ---IMMUTABLE---)
- /tank/backup/pro.sparsebundle contains bands/, mapped/, com.apple.TimeMachine.MachineID.plist (509 bytes), .plist.tmp (509 bytes, Dec 9 07:08), Results.plist, SnapshotHistory.plist, Info.plist/Info.bckup, lock (0 bytes)
- Files owned by davec:users; .tmp file present suggests an in-progress MachineID edit
- Exit code 0, no error

## Concepts
- Time Machine sparsebundle
- MachineID.plist UUID
- NAS backup storage

## Files
- `/tank/backup/pro.sparsebundle/com.apple.TimeMachine.MachineID.plist`

_Importance: 4 · Confidence: 1_
