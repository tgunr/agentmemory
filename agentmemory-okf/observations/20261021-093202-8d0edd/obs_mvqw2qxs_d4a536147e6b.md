---
type: Observation
title: Update troubleshooting skills
description: Patching nextcloud-restore and ollama-management skills
resource: agentmemory://observation/obs_mvqw2qxs_d4a536147e6b
tags: ["troubleshooting documentation", "load average diagnostics", "Ollama topology", "systemd service management", "fleet topology", "observation"]
timestamp: 2026-10-27T16:17:39.032782+00:00
source: agentmemory
session_id: 20261021_093202_8d0edd
importance: 5
confidence: 1
---
# Summary

The agent updated its internal troubleshooting knowledge base (skills) to include more accurate diagnostics for high CPU load averages and specific deployment patterns for Ollama in a multi-host environment.

## Facts
- Updated nextcloud-restore skill to emphasize that high load average may be a metric anomaly rather than I/O or database pressure.
- Added specific advice to check vmstat 1 2 and ps -eo stat to diagnose load averages.
- Updated ollama-management skill with detailed fleet topology: Mac mini (mini.local/10.1.2.7:11434) is the server; pve.root is a client.
- Added instructions for diagnosing ollama crash loops using systemctl show and journalctl.
- Added guidance on using systemctl mask to prevent unwanted ollama service restarts.

## Concepts
- troubleshooting documentation
- load average diagnostics
- Ollama topology
- systemd service management
- fleet topology

## Files
- `nextcloud-restore`
- `ollama-management`

_Importance: 5 · Confidence: 1_
