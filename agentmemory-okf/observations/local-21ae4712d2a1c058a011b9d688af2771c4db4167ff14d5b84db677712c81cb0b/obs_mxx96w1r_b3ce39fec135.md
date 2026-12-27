---
type: CommandRun
title: Cron email reveals syncoid snapshot cleanup failures on pve
description: Read email message 369843 via himalaya CLI
resource: agentmemory://observation/obs_mxx96w1r_b3ce39fec135
tags: ["cron email monitoring", "syncoid ZFS snapshot cleanup", "Proxmox VE", "himalaya email client", "commandrun"]
timestamp: 2026-12-21T12:30:49.023573+00:00
source: agentmemory
session_id: local-21ae4712d2a1c058a011b9d688af2771c4db4167ff14d5b84db677712c81cb0b
importance: 5
confidence: 1
---
# Summary

A terminal command read cron email message 369843 using the himalaya CLI, revealing that a syncoid-runner cleanup job on the Proxmox VE host pve.polymicro.net failed to destroy several ZFS snapshots because they could not be found. The errors span datasets data1/data, data1/repository, and data1/sources with snapshot names from 2026-12-21, suggesting the snapshots were already removed or never existed under those names.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369843, exit code 0, duration 1429ms
- Email from Cron Daemon <davec@carltontc.com> to root@pve.polymicro.net, subject: Cron <root@pve> /usr/local/bin/syncoid-runner --cleanup --dataset alpha/vz
- Multiple errors deleting ZFS snapshots on datasets data1/data, data1/repository, data1/sources: "could not find any snapshots to destroy; check snapshot names"
- Affected snapshots include autosnap hourly and syncoid_pve timestamps on 2026-12-21

## Concepts
- cron email monitoring
- syncoid ZFS snapshot cleanup
- Proxmox VE
- himalaya email client

_Importance: 5 · Confidence: 1_
