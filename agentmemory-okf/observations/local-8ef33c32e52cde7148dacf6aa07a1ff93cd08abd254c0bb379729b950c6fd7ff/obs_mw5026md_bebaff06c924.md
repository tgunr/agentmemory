---
type: CommandRun
title: Verified Proxmox VE pve-cluster health and config files
description: SSH to pve.local; reset and started pve-cluster; confirmed active state
resource: agentmemory://observation/obs_mw5026md_bebaff06c924
tags: ["Proxmox VE", "pve-cluster", "systemctl", "cluster quorum", "SSH", "commandrun"]
timestamp: 2026-11-06T13:17:57.633540+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

An SSH command was run against pve.local to reset and start the pve-cluster service, then verify it is active. The command also listed /etc/pve/ contents, QEMU and LXC configuration files, and scanned recent cluster logs for quorum, lock, error, or critical messages. The cluster is active and no concerning log entries were found.

## Facts
- Command executed over SSH to pve.local with 200s timeout, exit code 0
- pve-cluster service state: active after reset-failed and start
- /etc/pve/ contains: authkey.pub, datacenter.cfg, firewall, ha, local, lxc, mapping, nodes, openvz, priv, pve-root-ca.pem, pve-www.key, qemu-server, replication.cfg, sdn, storage.cfg, user.cfg, virtual-guest, vzdump.cron
- VM configs in /etc/pve/qemu-server/: 100.conf, 1010.conf, 106.conf, 107.conf, 108.conf, 109.conf plus backup ~ files
- LXC configs in /etc/pve/lxc/: 100.conf.save, 103.conf~, 105.conf~, 112.conf~, etc.code-workspace
- journalctl grep for quor/lock/error/crit since 07:18 returned no matches

## Concepts
- Proxmox VE
- pve-cluster
- systemctl
- cluster quorum
- SSH

## Files
- `/etc/pve/datacenter.cfg`
- `/etc/pve/qemu-server/100.conf`
- `/etc/pve/qemu-server/1010.conf`
- `/etc/pve/qemu-server/106.conf`
- `/etc/pve/qemu-server/107.conf`
- `/etc/pve/qemu-server/108.conf`
- `/etc/pve/qemu-server/109.conf`
- `/etc/pve/lxc/100.conf.save`

_Importance: 5 · Confidence: 1_
