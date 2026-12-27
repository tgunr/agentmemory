---
type: CommandRun
title: VM 100 status and config retrieved via SSH
description: SSH to pve.local checked pve-guests logs, qm status 100, and /etc/pve/qemu-server/100.conf
resource: agentmemory://observation/obs_mw51tqji_f34696361cf2
tags: ["Proxmox VE", "QEMU VM configuration", "pve-guests service", "qm status", "SSH remote command", "commandrun"]
timestamp: 2026-11-06T14:07:22.777832+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

SSH command executed on pve.local to inspect the pve-guests service journal for this boot, check VM 100 status via qm, and dump its QEMU configuration. The output confirms VM 100 (VOIP) is running and was started successfully by pve-guests.service. The config shows a Debian 12 netinst ISO attached as CDROM, 32G ZFS-backed SCSI disk, virtio networking on vmbr0, and 4GB RAM with 2 cores.

## Facts
- VM 100 status: running
- VM 100 name: VOIP, onboot: 1, ostype: l26
- Hardware: 1 socket, 2 cores, 4096 MB memory, CPU x86-64-v2-AES, numa: 0
- Disk: scsi0 local-zfs:vm-100-disk-0, 32G, iothread=1, scsihw: virtio-scsi-single
- Network: net0 virtio=BC:24:11:D3:53:D9, bridge=vmbr0, firewall=1
- CDROM: ide2 local:iso/debian-12.13.0-amd64-netinst.iso, media=cdrom, size=676M
- Boot order: scsi0;ide2
- UUID: d7b72814-3cb4-4ad2-9aec-5612c10d0330, vmgenid: a6de2e04-4402-41a3-a5a8-257108882c9e
- pve-guests.service started VM 100 with PID 11916 using pve-qemu-kvm_11.0.3-4; service exited status=0/SUCCESS

## Concepts
- Proxmox VE
- QEMU VM configuration
- pve-guests service
- qm status
- SSH remote command

## Files
- `/etc/pve/qemu-server/100.conf`

_Importance: 5 · Confidence: 1_
