---
type: CommandRun
title: SSH rsync Time Machine backup started on remote host
description: Ran rsync over SSH to root@10.1.2.1, backing up iMacM1.sparsebundle to /tank/backup/ via nohup
resource: agentmemory://observation/obs_mxg4nbpv_f1218fd0fd4c
tags: ["rsync", "Time Machine backup", "sparsebundle", "SSH", "nohup background process", "タイムマシン バックアップ", "commandrun"]
timestamp: 2026-12-09T12:51:32.755805+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A background rsync backup was initiated via SSH on a remote host, copying a Time Machine sparsebundle from /tmpool/timemachine to /tank/backup/. The process is running under nohup with logs written to /root/rsync-imacm1.log, and initial transfer throughput indicates a large backup is in progress.

## Facts
- Command executed over SSH as root@10.1.2.1 with BatchMode=yes
- Source path: /tmpool/timemachine/iMacM1.sparsebundle
- Destination path: /tank/backup/
- rsync run with nohup in background, output redirected to /root/rsync-imacm1.log
- rsync options: -a --info=progress2
- Command completed successfully with exit_code 0
- Observed transfer rates around 180-195 MB/s for the sparsebundle
- rsync reported 3330 total items to check, with file xfr#8 transferring 268,437,841 bytes
- Command duration was 45,677 ms

## Concepts
- rsync
- Time Machine backup
- sparsebundle
- SSH
- nohup background process
- タイムマシン バックアップ

## Files
- `/tmpool/timemachine/iMacM1.sparsebundle`
- `/tank/backup/`
- `/root/rsync-imacm1.log`

_Importance: 5 · Confidence: 1_
