---
type: discovery
title: Locate Kilo configuration and application directories
description: Scanning filesystem for Kilo-related directories and recent JSON files
resource: agentmemory://observation/obs_mvvljoqx_e0106d230541
tags: ["filesystem structure", "configuration management", "application support", "discovery"]
timestamp: 2026-10-30T23:21:44.448738+00:00
source: agentmemory
session_id: local-809603915d76a94867ca84ba378e25690ce720b560a15602b342808506964dc2
importance: 3
confidence: 1
---
# Summary

The agent performed a broad search across common configuration paths to identify the Kilo installation footprint. This establishes the workspace structure, including configuration files, agent management data, and backup directories.

## Facts
- Application Support directory: /Users/davec/Library/Application Support/Kilo Desktop
- Config directories found: ~/.config/kilo, ~/.kilo, ~/.kilocode
- Key configuration files: ~/.kilo/kilo.json, ~/.kilo/agent-manager.json
- Subdirectories in ~/.kilo: worktrees, skills, bin, plans, node_modules
- Backup directories exist: ~/.kilo.backup.20260606080010, ~/.kilocode.backup.20250830161139

## Concepts
- filesystem structure
- configuration management
- application support

## Files
- `/Users/davec/Library/Application Support/Kilo Desktop`
- `/Users/davec/.config/kilo`
- `/Users/davec/.kilo`
- `/Users/davec/.kilocode`
- `/Users/davec/.kilo/kilo.json`
- `/Users/davec/.kilo/agent-manager.json`

_Importance: 3 · Confidence: 1_
