---
type: Notification
title: Sanoid/Syncoid monitoring warning email read via himalaya
description: Read message 369767 from default account reporting ZFS backup warnings
resource: agentmemory://observation/obs_mxvqk6so_c74d7fc7e352
tags: ["Sanoid", "Syncoid", "ZFS snapshots", "himalaya CLI", "Proxmox VE", "notification"]
timestamp: 2026-12-20T11:01:30.596523+00:00
source: agentmemory
session_id: local-775f53d10e81d350397dd8eca902d6a5e612045a11e7d5d8235578b1faca3020
importance: 4
confidence: 1
---
# Summary

The agent read a monitoring alert email through the himalaya CLI email client. The message reports Sanoid/Syncoid backup warnings on a Proxmox VE host, listing multiple inaccessible remote datasets on syncoid.polymicro.net and missing ZFS snapshots on several tank datasets, indicating potential backup job failures.

## Facts
- Command: himalaya message read --account default 369767, exit code 0
- Email from root <davec@carltontc.com> to root@localhost, dated Sun, 20 Dec 2026 00:00:30 -0600
- Subject: Sanoid/Syncoid Monitoring: Warnings
- Warnings found on pve: inaccessible destinations root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources
- No snapshots found on destination tank/alpha/media, tank/alpha/sites, tank/dpool

## Concepts
- Sanoid
- Syncoid
- ZFS snapshots
- himalaya CLI
- Proxmox VE

_Importance: 4 · Confidence: 1_
