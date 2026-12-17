---
type: CommandRun
title: Search config.yaml for shell initialization files
description: Checking Hermes configuration for script paths
resource: agentmemory://observation/obs_munz6vei_601e33f53889
tags: ["shell initialization", "configuration management", "profile_cwd_sync.sh", "commandrun"]
timestamp: 2026-09-30T10:41:49.430562+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 3
confidence: 0.9
---
# Summary

The user searched the Hermes configuration file to identify which shell scripts are initialized on startup. This reveals a specific script responsible for synchronizing the current working directory.

## Facts
- The file ~/.hermes/config.yaml contains a shell_init_files key at line 225
- The configured shell initialization script is /Users/davec/.hermes/scripts/profile_cwd_sync.sh

## Concepts
- shell initialization
- configuration management
- profile_cwd_sync.sh

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/scripts/profile_cwd_sync.sh`

_Importance: 3 · Confidence: 0.9_
