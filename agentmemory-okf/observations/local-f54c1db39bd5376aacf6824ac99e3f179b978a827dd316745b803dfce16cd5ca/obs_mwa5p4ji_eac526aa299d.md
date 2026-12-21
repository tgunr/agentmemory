---
type: CommandRun
title: SSH inventory of Proxmox VE host pve (10.1.2.1)
description: Ran hostname, uptime, qm list, and pct list via BatchMode SSH
resource: agentmemory://observation/obs_mwa5p4ji_eac526aa299d
tags: ["Proxmox VE", "qm list", "virtual machine inventory", "SSH remote command execution", "commandrun"]
timestamp: 2026-11-10T03:54:36.985323+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 3
confidence: 1
---
# Summary

Executed a remote inventory command over SSH against a Proxmox VE host to check host uptime and list all QEMU VMs and LXC containers. The host "pve" is healthy with one running VM (VOIP) and multiple stopped macOS, Debian, Kali, and Proxmox-related VMs; no containers are configured. This establishes the current virtualization estate for potential migration or management tasks.

## Facts
- Connected to root@10.1.2.1 via SSH with BatchMode=yes and 8s connect timeout
- Hostname is "pve"; uptime 3 days, 14:21; load average 2.11, 1.97, 2.07
- VMID 100 "VOIP" is running with 4096 MB RAM and 32.00 GB bootdisk
- Stopped VMs include mojave, Xcode10, HACK-HIGHSIERRA, 10.14-MOJAVE, 10.15-CATALINA, 11.7-BIG-SUR, deb9, debian9, kali
- Stopped VMs prox8 and prox7 each have 65536 MB RAM and 132.00 GB bootdisk
- No LXC containers listed (pct list returned empty)
- Command exit code was 0 with no error output

## Concepts
- Proxmox VE
- qm list
- virtual machine inventory
- SSH remote command execution

_Importance: 3 · Confidence: 1_
