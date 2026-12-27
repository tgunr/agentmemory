---
type: Search
title: Search for desktop and TUI gateway references in Hermes agent codebase
description: Ran search_files on ~/.hermes/hermes-agent with pattern desktop|Desktop|HermesDesktop|app/desktop|tui_gateway
resource: agentmemory://observation/obs_mufm9zm5_497ea587ca18
tags: ["npm workspaces", "Docker Desktop", "TUI gateway", "cross-VM filesystem", "SQLite WAL", "search"]
timestamp: 2026-09-24T14:18:10.440272+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

A file search was performed across the Hermes agent codebase to locate desktop application and TUI gateway references. Results reveal a monorepo structure with an apps/desktop workspace, Docker Desktop-specific Compose configuration, a tui_gateway JSON-RPC backend for the Ink terminal UI, a desktop-categorized plugin catalog entry, and SQLite WAL logic that accounts for cross-VM filesystems used by Docker Desktop and similar tools.

## Facts
- package.json defines npm workspaces including apps/desktop with install:desktop and audit:desktop scripts
- docker-compose.windows.yml documents Docker Desktop compatibility changes: removes network_mode: host, uses explicit port mappings and Windows-style volume paths
- SECURITY.md identifies tui_gateway/ as the JSON-RPC backend for the Ink terminal UI, reached over local IPC
- plugin-catalog/blinkenbar.yaml is a community plugin categorized as desktop, description mentions Hermes Desktop
- hermes_state_wal.py handles cross-VM filesystem issues with Docker Desktop/OrbStack/Podman, refusing SQLite WAL on virtiofs/9p bind mounts to prevent silent corruption
- Search returned 223 total matches across multiple files; output was truncated

## Concepts
- npm workspaces
- Docker Desktop
- TUI gateway
- cross-VM filesystem
- SQLite WAL

## Files
- `/Users/davec/.hermes/hermes-agent/package.json`
- `/Users/davec/.hermes/hermes-agent/docker-compose.windows.yml`
- `/Users/davec/.hermes/hermes-agent/SECURITY.md`
- `/Users/davec/.hermes/hermes-agent/plugin-catalog/blinkenbar.yaml`
- `/Users/davec/.hermes/hermes-agent/hermes_state_wal.py`

_Importance: 5 · Confidence: 1_
