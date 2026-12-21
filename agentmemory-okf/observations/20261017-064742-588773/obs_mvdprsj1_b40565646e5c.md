---
type: CommandRun
title: Proxmox syncoid and sanoid systemd status check
description: SSH status check on pve.root for syncoid.service, syncoid-runner.timer, and failed units
resource: agentmemory://observation/obs_mvdprsj1_b40565646e5c
tags: ["Proxmox VE", "syncoid", "sanoid", "systemd service and timer units", "ZFS replication monitoring", "commandrun"]
timestamp: 2026-10-18T11:00:09.899288+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

A systemd status check was run over SSH on the Proxmox host pve.root. The syncoid service and replication timer were active or activating with successful results, but the sanoid-syncoid-monitor service had failed, indicating a monitoring unit issue separate from the syncoid replication job.

## Facts
- syncoid.service reported ActiveState=activating, Result=success, ExecMainStatus=0
- syncoid-runner.timer reported ActiveState=active
- sanoid-syncoid-monitor.service was in a failed state with description "Sanoid and Syncoid Monitoring Service"
- SSH command to pve.root exited with code 0

## Concepts
- Proxmox VE
- syncoid
- sanoid
- systemd service and timer units
- ZFS replication monitoring

_Importance: 4 · Confidence: 1_
