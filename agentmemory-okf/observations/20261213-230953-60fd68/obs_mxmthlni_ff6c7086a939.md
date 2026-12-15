---
type: discovery
title: Explore Hermes agent directory structure
description: Listing contents of ~/.hermes to identify configuration and state files
resource: agentmemory://observation/obs_mxmthlni_ff6c7086a939
tags: ["agent configuration", "sqlite state management", "directory structure mapping", "backup management", "discovery"]
timestamp: 2026-12-14T05:13:33.150372+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The agent performed a broad directory listing of the Hermes home directory to map out the environment. This revealed the storage locations for configuration, agent state, databases, and various cache/backup files.

## Facts
- The ~/.hermes directory contains numerous configuration backups (config.yaml.bak series).
- State is managed via SQLite databases: state.db, projects.db, sessions.db, and kanban.db.
- Core configuration is located at ~/.hermes/config.yaml and ~/.hermes/profile.yaml.
- System contains many temporary spawn-ledger.json files, suggesting high-frequency write operations or interrupted tasks.
- Presence of 'memories', 'skills', and 'shared-skills' directories indicates a modular agent capability architecture.

## Concepts
- agent configuration
- sqlite state management
- directory structure mapping
- backup management

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profile.yaml`
- `~/.hermes/state.db`
- `~/.hermes/projects.db`
- `~/.hermes/sessions.db`
- `~/.hermes/kanban.db`

_Importance: 4 · Confidence: 1_
