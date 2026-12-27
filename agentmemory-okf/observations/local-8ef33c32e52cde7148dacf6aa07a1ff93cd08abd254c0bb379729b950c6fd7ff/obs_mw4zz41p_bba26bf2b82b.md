---
type: Error
title: pve-cluster service failing in restart loop
description: Proxmox VE cluster filesystem service cannot start
resource: agentmemory://observation/obs_mw4zz41p_bba26bf2b82b
tags: ["Proxmox VE", "pve-cluster", "systemd service failure", "restart loop", "error"]
timestamp: 2026-11-06T13:15:34.328413+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 8
confidence: 1
---
# Summary

The remote journal shows pve-cluster.service entering a rapid auto-restart loop and ultimately failing with exit-code. systemd then stops retrying, leaving the Proxmox VE cluster filesystem service unavailable.

## Facts
- Service pve-cluster.service repeatedly restarted with 100ms interval.
- Restart counter reached 5 before systemd blocked further restarts.
- Final result: exit-code.
- Journal reports "Start request repeated too quickly" and "Service restart not allowed".
- Service ended in failed state.

## Concepts
- Proxmox VE
- pve-cluster
- systemd service failure
- restart loop

_Importance: 8 · Confidence: 1_
