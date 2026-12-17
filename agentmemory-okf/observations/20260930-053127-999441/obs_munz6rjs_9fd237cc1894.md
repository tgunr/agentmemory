---
type: CommandRun
title: Hermes system update and config validation
description: Running hermes update to sync profiles and services
resource: agentmemory://observation/obs_munz6rjs_9fd237cc1894
tags: ["YAML list vs string", "service restart", "database optimization", "config validation", "commandrun"]
timestamp: 2026-09-30T10:41:44.432322+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 5
confidence: 1
---
# Summary

The hermes update command successfully updated profiles and restarted the gateway service. However, it flagged a configuration error in config.yaml where a list should be represented as a YAML sequence rather than a quoted string.

## Facts
- Profiles 'shop' and 'systems' updated from config format v46 to v49
- Service ai.hermes.gateway was restarted
- Config issue detected in config.yaml: terminal.shell_init_files is a quoted string instead of a YAML list
- Optimization suggestion: hermes sessions optimize-storage can reclaim ~60% of state.db disk space

## Concepts
- YAML list vs string
- service restart
- database optimization
- config validation

## Files
- `config.yaml`

_Importance: 5 · Confidence: 1_
