---
type: CommandRun
title: List emails via himalaya CLI showing cron backup notifications
description: terminal command listing 15 recent email envelopes from default account
resource: agentmemory://observation/obs_mxu8yoqe_6af0d5c78a8f
tags: ["himalaya CLI", "email envelope listing", "syncoid ZFS backup", "cron notifications", "Proxmox VE", "commandrun"]
timestamp: 2026-12-19T10:01:07.766077+00:00
source: agentmemory
session_id: local-7cedf3155778b48730b0d0dc10458d9ceee010fa2598f572ae38ab53ecabbf89
importance: 5
confidence: 1
---
# Summary

The terminal command successfully listed 15 recent email envelopes using the himalaya CLI. The output includes automated cron notifications from a Proxmox VE server running syncoid-runner ZFS replication backups on multiple datasets, along with Sanoid/Syncoid monitoring alerts and various marketing emails.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 15 2>&1 | head -40
- Exit code: 0, status: ok, duration: 1637 ms
- Task ID: cron:4146a8cc1cca:65718b95f2fe40869b9acd831b99a2f2
- Emails include syncoid-runner cron jobs for ZFS datasets: alpha/data, beta/ai, alpha/sources, alpha/work, rpool/ROOT/pve-1, dpool
- Sender addresses include davec@carltontc.com and root@pve; dates range from 2026-12-18 to 2026-12-19
- Also includes Sanoid/Syncoid monitoring warnings and critical issues emails

## Concepts
- himalaya CLI
- email envelope listing
- syncoid ZFS backup
- cron notifications
- Proxmox VE

_Importance: 5 · Confidence: 1_
