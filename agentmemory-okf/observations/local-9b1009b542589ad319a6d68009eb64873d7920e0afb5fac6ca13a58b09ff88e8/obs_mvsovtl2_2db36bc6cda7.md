---
type: CommandRun
title: Pin kernel and reboot Proxmox host
description: Preparing system for a controlled reboot with specific kernel version
resource: agentmemory://observation/obs_mvsovtl2_2db36bc6cda7
tags: ["proxmox-boot-tool", "kernel pinning", "ZFS", "systemctl reboot", "Proxmox VE", "commandrun"]
timestamp: 2026-10-28T22:31:50.903158+00:00
source: agentmemory
session_id: local-9b1009b542589ad319a6d68009eb64873d7920e0afb5fac6ca13a58b09ff88e8
importance: 7
confidence: 1
---
# Summary

The agent executed a remote command on the Proxmox host (pve.root) to ensure the system boots into a specific kernel version (7.0.14-26-pve). After verifying system state and ZFS details, a non-blocking reboot was triggered.

## Facts
- Kernel version 7.0.14-26-pve was pinned for the next boot using proxmox-boot-tool.
- Target OS is Debian GNU/Linux 13 (trixie) running Proxmox VE 9.2.24.
- ZFS version is 2.4.4-pve1 with module 2.2.10-pve1.
- System reported 4 failed systemd units prior to reboot.
- Reboot was issued via systemctl reboot --no-block.

## Concepts
- proxmox-boot-tool
- kernel pinning
- ZFS
- systemctl reboot
- Proxmox VE

## Files
- `/etc/kernel/next-boot-pin`

_Importance: 7 · Confidence: 1_
