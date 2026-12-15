---
type: CommandRun
title: List home directory contents and sizes
description: Scanning user home directory for disk usage and symlinks
resource: agentmemory://observation/obs_mxohrlrm_6f104e74b878
tags: ["disk usage", "symlinks", "filesystem audit", "commandrun"]
timestamp: 2026-12-15T09:20:56.818908+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 2
confidence: 1
---
# Summary

The agent executed a shell loop to audit the size and symlink status of various directories in the home folder. This provides visibility into the local storage environment and major data repositories.

## Facts
- MCP is a symlink to AI/Servers/MCP
- MCL_Local is a large directory at 39G
- jo is a large directory at 4.1G
- data is 4.0G
- Factor is 1.9G
- openwebui_env is 1.6G
- usr is 1.3G

## Concepts
- disk usage
- symlinks
- filesystem audit

## Files
- `~/MCP`
- `~/MCL_Local`
- `~/jo`
- `~/data`

_Importance: 2 · Confidence: 1_
