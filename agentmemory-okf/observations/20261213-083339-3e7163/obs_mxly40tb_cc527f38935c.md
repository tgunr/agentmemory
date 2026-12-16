---
type: discovery
title: System Diagnostics and Hermes Environment Inspection
description: Comprehensive check of running processes, lock files, and state databases
resource: agentmemory://observation/obs_mxly40tb_cc527f38935c
tags: ["process monitoring", "file locking", "SQLite WAL mode", "system diagnostics", "discovery"]
timestamp: 2026-12-13T14:35:11.519581+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 5
confidence: 1
---
# Summary

The user executed a diagnostic command to audit the Hermes agent's runtime environment. This included inspecting process trees, identifying held locks in the ~/.hermes directory, and checking the integrity of the SQLite state database.

## Facts
- Hostname: Mini.local
- Running processes include python3, node (comfyui-mcp), process_supervisor.sh, and ui-tui/entry.js
- Active lock files detected: .mcp-discovery.lock, auth.lock, gateway.lock, provider_models_cache.json.lock
- SQLite state database is present at ~/.hermes/state.db with active WAL files (state.db-wal)
- Gateway state is tracked in ~/.hermes/gateway_state.json

## Concepts
- process monitoring
- file locking
- SQLite WAL mode
- system diagnostics

## Files
- `~/.hermes/gateway_state.json`
- `~/.hermes/backend.lock.json`
- `~/.hermes/state.db`
- `~/.hermes/state.db-wal`

_Importance: 5 · Confidence: 1_
