---
type: discovery
title: Discovery of Hermes session databases and recent sessions
description: Scanning profile directories for SQLite state databases
resource: agentmemory://observation/obs_muqlf3wh_fd8c09d2347a
tags: ["SQLite state management", "session persistence", "user profiles", "discovery"]
timestamp: 2026-10-02T06:39:37.599319+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 5
confidence: 1
---
# Summary

The agent executed a Python script to iterate through all Hermes profile SQLite databases to identify recent session IDs. This allows the agent to map the current context to specific session identifiers across different user profiles.

## Facts
- Hermes stores state in ~/.hermes/state.db and ~/.hermes/profiles/{profile}/state.db
- Current epoch is 1790923177
- Recent active sessions found in 'systems' profile (ID: 20261002_002841_3b850e) and 'cc' profile (ID: 20261002_011838_908e51)
- Session '20261002_011838_908e51' is explicitly mentioned in a title regarding moving a session to a profile and project

## Concepts
- SQLite state management
- session persistence
- user profiles

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/profiles/designer/state.db`
- `/Users/davec/.hermes/profiles/ollama/state.db`
- `/Users/davec/.hermes/profiles/personal/state.db`
- `/Users/davec/.hermes/profiles/ranch/state.db`
- `/Users/davec/.hermes/profiles/shop/state.db`
- `/Users/davec/.hermes/profiles/systems/state.db`

_Importance: 5 · Confidence: 1_
