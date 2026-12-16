---
type: discovery
title: Analyze agentmemory log rotation and storage
description: Inspecting log sizes, database storage, and rotation scripts
resource: agentmemory://observation/obs_mxmsepnk_0b40361d6f86
tags: ["log rotation", "copytruncate", "disk usage analysis", "bash scripting", "logrotate", "discovery"]
timestamp: 2026-12-14T04:43:18.752870+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 4
confidence: 1
---
# Summary

The user inspected the log and database footprint to understand disk usage. They reviewed the logrotate configuration and the custom bash script used to rotate agent logs to ensure effective disk space management and log retention.

## Facts
- Agentmemory logs occupy 264MB in ~/.agentmemory/logs, consisting of multiple compressed .gz files (approx 35-41MB each).
- The agentmemory database directory ~/data/agentmemory occupies 646MB.
- logrotate config is set for daily rotation, keeping 7 days with compression and copytruncate.
- The custom rotation script (~/.agentmemory/rotate-agentmemory-logs.sh) uses a copy-then-truncate approach to manage stdout/stderr logs when they exceed 50MB.

## Concepts
- log rotation
- copytruncate
- disk usage analysis
- bash scripting
- logrotate

## Files
- `~/.agentmemory/logs`
- `~/data/agentmemory`
- `~/.config/logrotate.d/agentmemory`
- `~/.agentmemory/rotate-agentmemory-logs.sh`

_Importance: 4 · Confidence: 1_
