---
type: discovery
title: Hermes Profile Directory Exploration
description: Listing files in Hermes profile and searching for personal assistant related files
resource: agentmemory://observation/obs_mxnu07a1_f7dddd46a4ba
tags: ["SQLite state management", "Plugin architecture", "Profile configuration", "Hermes profile", "discovery"]
timestamp: 2026-12-14T22:15:47.161309+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 4
confidence: 1
---
# Summary

The agent performed a discovery scan of the Hermes profile directory to understand the system architecture. It identified key data files like state.db, configuration files, and the plugin structure, as well as searched for files related to 'personal assistant'.

## Facts
- Hermes profile directory is located at /Users/davec/.hermes/profiles/free/
- Core state is maintained in state.db (SQLite) and state.db-wal
- Configuration is managed via config.yaml and profile.yaml
- Found plugins including elevenlabs-music and cua-spaces
- Key directories identified: skills, sessions, memories, logs, checkpoints, and bot_relay

## Concepts
- SQLite state management
- Plugin architecture
- Profile configuration
- Hermes profile

## Files
- `/Users/davec/.hermes/profiles/free/state.db`
- `/Users/davec/.hermes/profiles/free/config.yaml`
- `/Users/davec/.hermes/profiles/free/profile.yaml`
- `/Users/davec/.hermes/profiles/free/projects.db`

_Importance: 4 · Confidence: 1_
