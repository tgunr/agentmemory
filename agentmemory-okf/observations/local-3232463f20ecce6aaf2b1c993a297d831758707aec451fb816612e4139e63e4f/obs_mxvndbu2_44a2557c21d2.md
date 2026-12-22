---
type: CommandRun
title: Read Sanoid/Syncoid monitoring emails via himalaya
description: Retrieved messages 369697 and 369696 from default account using himalaya CLI
resource: agentmemory://observation/obs_mxvndbu2_44a2557c21d2
tags: ["Sanoid/Syncoid monitoring", "himalaya email CLI", "Proxmox backup snapshots", "commandrun"]
timestamp: 2026-12-20T09:32:11.687721+00:00
source: agentmemory
session_id: local-3232463f20ecce6aaf2b1c993a297d831758707aec451fb816612e4139e63e4f
importance: 5
confidence: 1
---
# Summary

Read two monitoring emails from a Proxmox (pve) Sanoid/Syncoid setup using the himalaya CLI. The warnings email (369697) lists multiple inaccessible syncoid destinations and missing/old snapshots, while the critical issues email (369696) reports errors in recent syncoid logs. Both are plain-text messages from root@localhost dated 2026-12-19.

## Facts
- Command used himalaya message read --account default for messages 369697 and 369696
- Output piped through python3 /tmp/cleanmail.py and head
- Message 369697 subject: Sanoid/Syncoid Monitoring: Warnings; Date: Sat, 19 Dec 2026 00:00:28 -0600; From/To: root/root@localhost
- Message 369696 subject: Sanoid/Syncoid Monitoring: Critical Issues; same date and sender
- Warnings on pve include inaccessible destinations (root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources), missing snapshots (tank/alpha/media, tank/alpha/sites, tank/dpool), and old snapshots on tank/alpha/mysql (42 days)
- Critical Issues message reports errors found in recent syncoid logs

## Concepts
- Sanoid/Syncoid monitoring
- himalaya email CLI
- Proxmox backup snapshots

## Files
- `/tmp/cleanmail.py`

_Importance: 5 · Confidence: 1_
