---
type: CommandRun
title: Proxmox onboot check found VM 100 VOIP
description: Remote SSH check of Proxmox VM/container autostart settings and running VMs
resource: agentmemory://observation/obs_mw50bk3f_763ec4fbad45
tags: ["Proxmox VE", "onboot autostart", "qm list", "VMID 100", "SSH remote command", "commandrun"]
timestamp: 2026-11-06T13:25:14.998744+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 3
confidence: 1
---
# Summary

A remote Proxmox check identified VM 100 named VOIP as the only VM or container configured to autostart on boot. No LXC containers had onboot enabled, and no running VM rows appeared in qm list. This clarifies the current autostart inventory and boot-related state.

## Facts
- Command ran over SSH to pve.local with sudo bash and searched /etc/pve/qemu-server/*.conf and /etc/pve/lxc/*.conf for lines matching ^onboot: 1.
- Only /etc/pve/qemu-server/100.conf matched, containing name: VOIP and onboot: 1.
- No /etc/pve/lxc/*.conf files matched onboot: 1.
- The grep for name, hostname, onboot, and startup in matching configs printed only name and onboot; no hostname or startup entries were shown.
- The filtered qm list output contained only the header row, with no running VM rows printed.

## Concepts
- Proxmox VE
- onboot autostart
- qm list
- VMID 100
- SSH remote command

## Files
- `/etc/pve/qemu-server/100.conf`

_Importance: 3 · Confidence: 1_
