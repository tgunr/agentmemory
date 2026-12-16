---
type: CommandRun
title: List Hermes Application Support directory contents
description: Remote exploration of Hermes configuration and state files via SSH
resource: agentmemory://observation/obs_mvwzg3hg_d93ec5e5d3f7
tags: ["application state", "configuration files", "Hermes", "macOS Application Support", "commandrun"]
timestamp: 2026-10-31T22:38:37.726896+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 3
confidence: 1
---
# Summary

Executed a remote SSH command to inspect the Hermes application support directory. This reveals the structure of stored application state, connection details, and configuration files, which is useful for understanding how the Hermes client persists data.

## Facts
- Directory: ~/Library/Application Support/Hermes/
- Found various JSON configuration files including zoom-state.json, connections.json, project-dir.json, and secure-token-storage.json
- Includes backend-ownership.json and desktop-installation.json
- Standard Chromium-like directory structure (Cache, Cookies, Local Storage, etc.) is present

## Concepts
- application state
- configuration files
- Hermes
- macOS Application Support

## Files
- `~/Library/Application Support/Hermes/zoom-state.json`
- `~/Library/Application Support/Hermes/connections.json`
- `~/Library/Application Support/Hermes/project-dir.json`
- `~/Library/Application Support/Hermes/connection.json`
- `~/Library/Application Support/Hermes/disable-f12.json`
- `~/Library/Application Support/Hermes/desktop-installation.json`
- `~/Library/Application Support/Hermes/translucency.json`
- `~/Library/Application Support/Hermes/secure-token-storage.json`
- `~/Library/Application Support/Hermes/keep-awake.json`
- `~/Library/Application Support/Hermes/backend-ownership.json`

_Importance: 3 · Confidence: 1_
