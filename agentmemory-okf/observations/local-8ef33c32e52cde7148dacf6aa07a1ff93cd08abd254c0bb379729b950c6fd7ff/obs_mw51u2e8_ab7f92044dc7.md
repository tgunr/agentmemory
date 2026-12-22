---
type: CommandRun
title: Proxmox VM 100 status, ballooning, and agent check
description: Remote SSH check on pve.local for VM 100
resource: agentmemory://observation/obs_mw51u2e8_ab7f92044dc7
tags: ["Proxmox VE qm CLI", "QEMU guest agent", "QEMU ballooning", "VM status monitoring", "commandrun"]
timestamp: 2026-11-06T14:07:38.142059+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 3
confidence: 1
---
# Summary

A remote SSH check on pve.local inspected Proxmox VM 100 using qm status, qm agent ping, and qm monitor. The VM is running and balloon memory is at its maximum reported value, but no QEMU guest agent is configured. This means guest-agent checks are unavailable while hypervisor status and balloon metrics remain accessible.

## Facts
- SSH command to pve.local completed with exit code 0.
- qm status 100 --verbose reported balloon value 4294967296 and ballooninfo actual 4294967296 with max_mem 4294967296 and total_mem 4105351168.
- Ballooninfo free_mem was 2878251008, mem_swapped_in and mem_swapped_out were 0, major_page_faults was 2121, and minor_page_faults was 2246939.
- qm agent 100 ping returned "No QEMU guest agent configured".
- qm monitor 100 with info status showed "VM status: running".

## Concepts
- Proxmox VE qm CLI
- QEMU guest agent
- QEMU ballooning
- VM status monitoring

_Importance: 3 · Confidence: 1_
