---
type: CommandRun
title: Restart Proxmox cluster and dependents after reboot
description: pve-cluster remained activating after attempted recovery
resource: agentmemory://observation/obs_mw500s51_eabdafbcabca
tags: ["Proxmox cluster recovery", "systemd service state", "pve-cluster activation", "commandrun"]
timestamp: 2026-11-06T13:16:52.211257+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 6
confidence: 1
---
# Summary

The recovery command started pve-cluster and attempted to bring up dependent services. Most core services became active, but pve-cluster never reached active and pve-guests plus pve-ha-lrm remained inactive, indicating the cluster startup is still incomplete.

## Facts
- pve-cluster reported activating immediately after the 5-second wait
- pve-cluster was still activating after the additional 12-second wait
- pve-firewall, pvestatd, pvescheduler, pveproxy, and pve-ha-crm were active
- pve-guests was inactive
- pve-ha-lrm was inactive
- spiceterm.service was not found
- Access to /etc/pve/priv/ was denied for the listing attempt

## Concepts
- Proxmox cluster recovery
- systemd service state
- pve-cluster activation

_Importance: 6 · Confidence: 1_
