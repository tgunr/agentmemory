---
type: CommandRun
title: SSH backup of Hermes config on pve.local
description: Created timestamped backup before potential config changes
resource: agentmemory://observation/obs_mtkc6aa1_5577e92b834e
tags: ["configuration backup", "SSH remote execution", "timestamped file versioning", "commandrun"]
timestamp: 2026-09-02T16:54:29.978888+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A timestamped backup of the Hermes configuration file was created on remote host pve.local via SSH. The presence of multiple recent backups indicates this is a routine precaution before modifying the config, providing rollback points for the Hermes setup.

## Facts
- Executed SSH command on pve.local to copy ~/.hermes/config.yaml to a timestamped .bak file
- Backup created: /home/davec/.hermes/config.yaml.bak.20260902-115429
- Two prior backups exist from 112701 and 111641 on the same date
- Command completed with exit code 0 and no errors

## Concepts
- configuration backup
- SSH remote execution
- timestamped file versioning

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/config.yaml.bak.*`

_Importance: 5 · Confidence: 1_
