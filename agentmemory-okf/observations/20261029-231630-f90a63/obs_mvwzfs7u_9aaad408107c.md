---
type: CommandRun
title: Network configuration and SSH connectivity diagnostic
description: Inspecting local IP, hostname, and SSH connection profiles via connections.json
resource: agentmemory://observation/obs_mvwzfs7u_9aaad408107c
tags: ["SSH connectivity", "network configuration", "JSON configuration", "Hermes connections", "commandrun"]
timestamp: 2026-10-31T22:38:23.123984+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 4
confidence: 1
---
# Summary

The user ran a diagnostic script to identify the local machine's identity and inspect the Hermes connection manager's configuration. This verifies how the system maps connection IDs to hosts and assesses SSH performance across different addressing methods.

## Facts
- Local IP address is 10.1.2.7
- Hostname is Mini.local
- Hermes connections.json contains profiles for 'local', 'mini' (mini.local), and 'pve' (pve.local)
- The primary connection is set to 'local'
- SSH latency is comparable for hostname (mini.local) and IP (192.168.88.7), both roughly 0.6-0.7s total

## Concepts
- SSH connectivity
- network configuration
- JSON configuration
- Hermes connections

## Files
- `~/Library/Application Support/Hermes/connections.json`

_Importance: 4 · Confidence: 1_
