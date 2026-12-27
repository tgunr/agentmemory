---
type: CommandRun
title: Remote rsync backup initiated via SSH
description: Started background rsync of Time Machine sparsebundles from root@10.1.2.1
resource: agentmemory://observation/obs_mxg4ynq9_2dd9859c7e7a
tags: ["SSH remote execution", "rsync incremental backup", "Time Machine sparsebundle", "nohup background process", "commandrun"]
timestamp: 2026-12-09T13:00:21.537367+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A remote backup was initiated over SSH to root@10.1.2.1, launching rsync in the background to copy Time Machine sparsebundle files from /tmpool/timemachine to /tank/backup/. The process was started with nohup and logged to /root/rsync-pro.log, and pgrep confirmed multiple rsync workers were actively running for both pro.sparsebundle and iMacM1.sparsebundle.

## Facts
- SSH command executed against root@10.1.2.1 using BatchMode=yes
- Source directory: /tmpool/timemachine; destination: /tank/backup/
- Backing up pro.sparsebundle and iMacM1.sparsebundle via rsync -a --info=progress2
- Rsync launched with nohup in background; output logged to /root/rsync-pro.log
- pgrep confirmed multiple rsync PIDs running (e.g., 2314945, 2314947, 2314948 for pro.sparsebundle)
- Command completed successfully with exit_code 0 and duration 13600ms

## Concepts
- SSH remote execution
- rsync incremental backup
- Time Machine sparsebundle
- nohup background process

## Files
- `/tank/backup/`
- `/tmpool/timemachine/`
- `/root/rsync-pro.log`

_Importance: 5 · Confidence: 1_
