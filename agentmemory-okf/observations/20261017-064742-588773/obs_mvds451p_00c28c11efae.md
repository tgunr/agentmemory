---
type: CommandRun
title: Verified syncoid sources config and SSH key auth to offsite
description: Ran via SSH on pve.root from workspace pveroot
resource: agentmemory://observation/obs_mvds451p_00c28c11efae
tags: ["syncoid configuration", "SSH key authentication", "Proxmox backup replication", "syncoid設定", "commandrun"]
timestamp: 2026-10-18T12:05:45.226505+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

Engineer inspected the syncoid sources replication configuration on pve.root and validated that the configured SSH key both exists with correct permissions and successfully authenticates to the offsite target syncoid.polymicro.net. This confirms the backup/replication path for the alpha/sources dataset is properly configured and reachable.

## Facts
- syncoid.conf [alpha/sources] block exists at /etc/syncoid/syncoid.conf with destination_1=tank/alpha/sources and destination_2=root@syncoid.polymicro.net:data1/sources
- option_exclude is set to "*/build:*/dist:*/target:*/.git" and option_sshkey=/root/.ssh/id_rsa.pve.root
- SSH private key /root/.ssh/id_rsa.pve.root exists with permissions -rw------- owned by root
- BatchMode SSH to root@syncoid.polymicro.net using that key returned KEY_AUTH_OK, confirming key-based authentication works

## Concepts
- syncoid configuration
- SSH key authentication
- Proxmox backup replication
- syncoid設定

## Files
- `/etc/syncoid/syncoid.conf`
- `/root/.ssh/id_rsa.pve.root`

_Importance: 5 · Confidence: 1_
