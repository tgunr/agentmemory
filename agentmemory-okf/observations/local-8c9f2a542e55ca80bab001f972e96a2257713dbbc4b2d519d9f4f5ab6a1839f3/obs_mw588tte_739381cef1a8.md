---
type: CommandRun
title: Remote ZFS snapshot pruning script failed
description: SSH to syncoid.polymicro.net via root@10.1.2.1
resource: agentmemory://observation/obs_mw588tte_739381cef1a8
tags: ["ZFS snapshot pruning", "SSH remote execution with heredoc", "BatchMode SSH key authentication", "commandrun"]
timestamp: 2026-11-06T17:07:04.551456+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

A remote shell script intended to prune old ZFS snapshots on syncoid.polymicro.net was deployed via SSH heredoc but failed to execute properly. The script could not create /tmp/del-home.txt or /tmp/prune-snaps.log, suggesting it either did not run or /tmp was not writable/available in the execution context. As a result, no snapshots were deleted and 2055 remain.

## Facts
- Command ran via SSH with BatchMode=yes, key-based auth to root@10.1.2.1 then root@syncoid.polymicro.net
- Script /tmp/prune-snaps.sh was created via heredoc and marked executable
- Errors: "sh: cannot open /tmp/del-home.txt: No such file or directory" and "tail: /tmp/prune-snaps.log: No such file or directory"
- Script output never appeared; STARTED echoed but log file was not created
- REMAINING snapshot count: 2055 ZFS snapshots still exist
- Exit code was 0 despite errors; user approval was required and granted

## Concepts
- ZFS snapshot pruning
- SSH remote execution with heredoc
- BatchMode SSH key authentication

## Files
- `/tmp/prune-snaps.sh`
- `/tmp/del-home.txt`
- `/tmp/prune-snaps.log`

_Importance: 5 · Confidence: 1_
