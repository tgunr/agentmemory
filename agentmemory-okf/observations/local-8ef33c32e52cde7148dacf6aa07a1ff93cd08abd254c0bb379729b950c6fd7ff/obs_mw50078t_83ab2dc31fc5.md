---
type: CommandRun
title: pve-cluster start failed on pve.local: missing corosync.conf
description: SSH diagnostic to pve.local checking hosts, interfaces, and cluster services
resource: agentmemory://observation/obs_mw50078t_83ab2dc31fc5
tags: ["Proxmox VE", "pve-cluster", "corosync", "cluster configuration", "commandrun"]
timestamp: 2026-11-06T13:16:25.129804+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

Ran an SSH command on pve.local to inspect hosts, IP addresses, and attempt to start pve-cluster. The cluster service failed because /etc/pve/corosync.conf is missing, meaning the node is not joined to a Proxmox cluster. Some cluster config files exist (datacenter.cfg, authkey.pub) but corosync.conf is absent, preventing cluster startup.

## Facts
- pve-cluster.service failed to start; control process exited with error code; status shows activating
- /etc/pve/corosync.conf does not exist - node is not part of a cluster
- /etc/pve contains authkey.pub, authkey.pub.old, datacenter.cfg, firewall but no corosync.conf
- Hosts entries: bluesky.polymicro.net (69.8.65.16), syncoid.polymicro.net (216.218.240.176)
- Interfaces: eno1 192.168.88.2/24, eno2 10.1.2.1/24, eno3 10.1.3.1/24, vmbr0 10.1.1.1/24, podman0 10.88.0.1/16

## Concepts
- Proxmox VE
- pve-cluster
- corosync
- cluster configuration

## Files
- `/etc/pve/corosync.conf`
- `/etc/pve/datacenter.cfg`
- `/etc/hosts`

_Importance: 5 · Confidence: 1_
