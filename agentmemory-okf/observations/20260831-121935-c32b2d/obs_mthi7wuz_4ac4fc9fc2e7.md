---
type: CommandRun
title: List /tmp directory contents for grok-related files
description: Routine filesystem inspection
resource: agentmemory://observation/obs_mthi7wuz_4ac4fc9fc2e7
tags: ["filesystem inspection", "grok export artifacts", "commandrun"]
timestamp: 2026-08-31T17:20:25.113666+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 2
confidence: 1
---
# Summary

A directory listing was performed to locate grok-related files under /tmp. Three grok artifacts were found: grok-projects.py, grok-export, and grok-export-inspect, the latter holding production backend and billing/auth/asset server exports. The listing also revealed a large collection of unrelated temporary files.

## Facts
- Command: ls /tmp/grok* 2>/dev/null; ls /tmp | head -30
- /tmp/grok-projects.py exists
- /tmp/grok-export contains a ttl file
- /tmp/grok-export-inspect contains prod-grok-backend.json, prod-mc-auth-mgmt-api.json, prod-mc-billing.json, and several prod-mc-asset-server sample files
- /tmp contains numerous other files including logs, JSON, scripts, and databases
- Exit code 0, no error

## Concepts
- filesystem inspection
- grok export artifacts

## Files
- `/tmp/grok-projects.py`
- `/tmp/grok-export`
- `/tmp/grok-export-inspect`

_Importance: 2 · Confidence: 1_
