---
type: CommandRun
title: Queried syncoid.conf destinations on remote PVE host
description: SSH to pve.root, grepped /etc/syncoid/syncoid.conf for data1/polymicro/sshkey
resource: agentmemory://observation/obs_mvdpu6sy_8bd5ddf9fc31
tags: ["syncoid ZFS replication", "SSH key authentication", "Proxmox VE backup configuration", "commandrun"]
timestamp: 2026-10-18T11:02:01.712801+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

Ran a remote grep on the Proxmox VE root host to inspect syncoid replication job configuration. Found three destination_2 entries pointing to root@syncoid.polymicro.net:data1/{data,repository,sources}, each paired with option_sshkey = /root/.ssh/id_rsa.pve.root. This confirms ZFS send/receive targets and SSH authentication keys used for offsite replication.

## Facts
- Executed: ssh pve.root 'grep -n "data1\|polymicro\|sshkey" /etc/syncoid/syncoid.conf | head -20'
- Exit code: 0
- File inspected: /etc/syncoid/syncoid.conf on remote host pve.root
- Line 37: destination_2 = root@syncoid.polymicro.net:data1/data
- Line 40: option_sshkey = /root/.ssh/id_rsa.pve.root
- Line 87: destination_2 = root@syncoid.polymicro.net:data1/repository
- Line 89: option_sshkey = /root/.ssh/id_rsa.pve.root
- Line 99: destination_2 = root@syncoid.polymicro.net:data1/sources
- Line 102: option_sshkey = /root/.ssh/id_rsa.pve.root

## Concepts
- syncoid ZFS replication
- SSH key authentication
- Proxmox VE backup configuration

## Files
- `/etc/syncoid/syncoid.conf`

_Importance: 4 · Confidence: 1_
