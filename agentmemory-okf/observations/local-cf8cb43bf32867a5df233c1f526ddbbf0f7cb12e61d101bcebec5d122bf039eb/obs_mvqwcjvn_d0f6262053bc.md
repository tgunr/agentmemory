---
type: CommandRun
title: Remote Proxmox Host Discovery
description: SSH command to inspect OS and virtualization status
resource: agentmemory://observation/obs_mvqwcjvn_d0f6262053bc
tags: ["Proxmox VE", "Debian bookworm", "QEMU/KVM virtualization", "LXC containers", "commandrun"]
timestamp: 2026-10-27T16:25:16.447418+00:00
source: agentmemory
session_id: local-cf8cb43bf32867a5df233c1f526ddbbf0f7cb12e61d101bcebec5d122bf039eb
importance: 5
confidence: 1
---
# Summary

The agent executed a remote SSH command to identify the target host's OS and current workload status. The results confirm a Debian 12 Proxmox environment with multiple stopped virtual machines, including macOS guests.

## Facts
- Host identity: pve (Debian 12 bookworm)
- System uses Proxmox virtualization (indicated by qm and pct tools)
- Detected several stopped VMs/Containers (VMIDs 106-117, 1010)
- VMs include various macOS versions (Mojave, High Sierra, Catalina, Big Sur) and Linux distributions

## Concepts
- Proxmox VE
- Debian bookworm
- QEMU/KVM virtualization
- LXC containers

_Importance: 5 · Confidence: 1_
