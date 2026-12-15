---
type: discovery
title: Explore Hermes configuration directory
description: Listing files in ~/.hermes to identify configuration and backup patterns
resource: agentmemory://observation/obs_mtzdq3yo_fc392fdce933
tags: ["YAML configuration", "file backup strategy", "environment variables", "discovery"]
timestamp: 2026-09-13T05:34:27.212692+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 3
confidence: 1
---
# Summary

The user explored the contents of the Hermes home directory to understand the file structure. This reveals the location of the main configuration file and a large number of backups, which is useful for recovery or auditing changes.

## Facts
- The directory ~/.hermes contains a primary configuration file: config.yaml
- Multiple configuration backups exist with various naming conventions (e.g., .bak, .bak.timestamp, .corrupt.timestamp.bak)
- Presence of .env, auth.json, and credentials/ directory suggests sensitive configuration is stored here
- Significant log file detected: agentmemory_observer_debug.log (approx. 19MB)

## Concepts
- YAML configuration
- file backup strategy
- environment variables

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/auth.json`
- `~/.hermes/agentmemory_observer_debug.log`

_Importance: 3 · Confidence: 1_
