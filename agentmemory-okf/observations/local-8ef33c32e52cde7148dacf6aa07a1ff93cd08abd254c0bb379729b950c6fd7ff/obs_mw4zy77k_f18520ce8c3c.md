---
type: CommandRun
title: Proxmox VE cluster services failing on pve.local
description: SSH diagnostic command checking pve-cluster and pvestatd service logs
resource: agentmemory://observation/obs_mw4zy77k_f18520ce8c3c
tags: ["Proxmox VE", "pve-cluster", "pmxcfs", "systemd service failure", "commandrun"]
timestamp: 2026-11-06T13:14:51.773144+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 6
confidence: 1
---
# Summary

An SSH diagnostic command was run against pve.local to inspect pve-cluster and pvestatd systemd services. Both services are in a failed state: pve-cluster could not start because pmxcfs exited with status 255/EXCEPTION, and pvestatd also failed to start and will not restart. This indicates a Proxmox VE cluster filesystem/daemon outage requiring further investigation of pmxcfs and cluster configuration.

## Facts
- Target host: pve.local
- pve-cluster.service Active: failed (Result: exit-code) since Fri 2026-11-06 06:53:28 CST
- pve-cluster start request repeated too quickly; service restart not allowed
- ExecStart=/usr/bin/pmxcfs exited with status=255/EXCEPTION (PID 7681)
- pvestatd.service failed; service will not restart; consumed 1.171s CPU, 107.4M memory peak
- SSH command exit_code: 0

## Concepts
- Proxmox VE
- pve-cluster
- pmxcfs
- systemd service failure

_Importance: 6 · Confidence: 1_
