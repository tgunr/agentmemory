---
type: CommandRun
title: Time Machine sparsebundle re-sync on 10.1.2.1
description: SSH to root@10.1.2.1: moved existing sparsebundles to .pre-resync backups and launched background rsync from /tmpool/timemachine to /tank/backup
resource: agentmemory://observation/obs_mxg6e2jl_f9408785e1d7
tags: ["Time Machine sparsebundle", "rsync backup sync", "SSH remote execution", "sparsebundle re-sync", "commandrun"]
timestamp: 2026-12-09T13:40:20.193537+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 6
confidence: 1
---
# Summary

An SSH command to the remote host 10.1.2.1 backed up existing Time Machine sparsebundles in /tank/backup by renaming them with a pre-resync timestamp, then launched a background rsync from /tmpool/timemachine to re-copy both sparsebundles into /tank/backup. The rsync processes were confirmed running, indicating the re-sync started successfully.

## Facts
- Command executed over SSH as root@10.1.2.1 with exit code 0 and no error; runtime ~48s
- In /tank/backup, pro.sparsebundle and iMacM1.sparsebundle were renamed to pro.sparsebundle.pre-resync-202612090740 and iMacM1.sparsebundle.pre-resync-202612090740
- A background nohup rsync was started from /tmpool/timemachine copying pro.sparsebundle and iMacM1.sparsebundle into /tank/backup, logging to /root/rsync-tm2.log
- pgrep confirmed two rsync processes (PIDs 2443736 and 2443738) running with the intended command

## Concepts
- Time Machine sparsebundle
- rsync backup sync
- SSH remote execution
- sparsebundle re-sync

## Files
- `/tank/backup`
- `/tmpool/timemachine`
- `/root/rsync-tm2.log`

_Importance: 6 · Confidence: 1_
