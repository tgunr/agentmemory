---
type: CommandRun
title: Himalaya email search for 2026-12-20 and 2026-12-21
description: Ran himalaya envelope search via terminal for two dates; returned email headers including cron backup jobs and service notifications
resource: agentmemory://observation/obs_mxxn4hd5_fee0ef403c46
tags: ["himalaya email search", "syncoid cron backup", "Sanoid monitoring", "ZFS replication", "commandrun"]
timestamp: 2026-12-21T19:00:51.305778+00:00
source: agentmemory
session_id: local-41d39e66a3489b9c7d8511937efb61ede10c6de6023835647314ffec8df59a5a
importance: 3
confidence: 1
---
# Summary

A terminal command searched the default email account via himalaya for messages dated 2026-12-20 and 2026-12-21. The search succeeded and returned header listings showing automated ZFS backup cron jobs (syncoid-runner), Sanoid/Syncoid monitoring alerts, and various service notifications, providing a snapshot of system backup activity and inbound mail for those dates.

## Facts
- Command: himalaya envelope search -s 40 --account default "date $d" for d in 2026-12-21 2026-12-20
- Status: ok, duration 3471 ms, no error
- Task ID: cron:4146a8cc1cca:e6b220a6c719404f9d40b47540541f9c
- Found syncoid-runner cron emails from root@pve for datasets dpool, rpool/ROOT/pve-1, beta/ai, alpha/work, alpha/sources, alpha/data
- Found Sanoid/Syncoid Monitoring: Critical Issues and Warnings emails from root dated 2026-12-21 00:00-06:00
- Other emails: FedEx delivery, MuseHub, Ollama models, Robinhood transfer, USAA deposit, Northridge rent post

## Concepts
- himalaya email search
- syncoid cron backup
- Sanoid monitoring
- ZFS replication

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
