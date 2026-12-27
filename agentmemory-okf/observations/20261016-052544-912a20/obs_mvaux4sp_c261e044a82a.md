---
type: CommandRun
title: Verified Proxmox SSH connectivity and stopped tunnel
description: post_tool_call terminal command
resource: agentmemory://observation/obs_mvaux4sp_c261e044a82a
tags: ["SSH tunnel", "Proxmox VE", "cold start", "commandrun"]
timestamp: 2026-10-16T11:00:58.625720+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 5
confidence: 1
---
# Summary

Checked that Proxmox VE host pve.local is reachable via SSH (rc=0), then stopped the SSH tunnel to port 22223 and confirmed no tunnel process remains, reproducing a cold-start condition.

## Facts
- SSH to davec@pve.local returned rc=0 (host reachable)
- ~/.boomerang/setup_tunnel.sh stop executed successfully
- No ssh -N -R 22223 tunnel process running after stop
- Exit code 0, no errors

## Concepts
- SSH tunnel
- Proxmox VE
- cold start

## Files
- `~/.boomerang/setup_tunnel.sh`

_Importance: 5 · Confidence: 1_
