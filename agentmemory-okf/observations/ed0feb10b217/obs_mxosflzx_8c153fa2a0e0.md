---
type: CommandRun
title: Remote hardware and VM discovery via SSH
description: Inventorying Supermicro host via SSH and IPMI/dmidecode
resource: agentmemory://observation/obs_mxosflzx_8c153fa2a0e0
tags: ["hardware inventory", "IOMMU", "dmidecode", "IPMI", "Proxmox qm", "virtualization", "commandrun"]
timestamp: 2026-12-15T14:19:33.021651+00:00
source: agentmemory
session_id: ed0feb10b217
importance: 5
confidence: 1
---
# Summary

Executed a multi-part remote command to audit the physical and virtual state of a Supermicro host. The audit covers chassis info, power supply status, IOMMU capabilities, and current VM workloads.

## Facts
- Manufacturer: Supermicro
- PSU: Dual PWS-1K28P-SQ (1280 W, Status: OK)
- IOMMU is enabled (DMAR: IOMMU enabled)
- Host is running Proxmox/KVM with multiple VMs (e.g., VOIP running, several macOS/Debian VMs stopped)
- IOMMU groups detected: 0

## Concepts
- hardware inventory
- IOMMU
- dmidecode
- IPMI
- Proxmox qm
- virtualization

## Files
- `10.1.2.1`

_Importance: 5 · Confidence: 1_
