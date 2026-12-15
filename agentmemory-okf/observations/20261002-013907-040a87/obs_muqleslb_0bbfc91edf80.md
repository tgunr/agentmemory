---
type: discovery
title: Locate and inspect Hermes state.db files
description: Searching for session SID 20261002_011838_908e51 across profiles
resource: agentmemory://observation/obs_muqleslb_0bbfc91edf80
tags: ["SQLite schema mismatch", "database profile management", "hermes state database", "discovery"]
timestamp: 2026-10-02T06:39:22.941284+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 5
confidence: 1
---
# Summary

The agent executed a Python script to scan multiple Hermes profile SQLite databases for a specific session ID. The search failed across all profiles because the 'sessions' table schema does not contain a 'project' column.

## Facts
- Candidate DBs found in ~/.hermes/state.db and ~/.hermes/profiles/*/state.db
- All scanned databases failed with error: "no such column: project" in the sessions table
- The script attempted to query columns: id, title, project, workspace_path, created_at

## Concepts
- SQLite schema mismatch
- database profile management
- hermes state database

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/profiles/default/state.db`
- `/Users/davec/.hermes/profiles/designer/state.db`
- `/Users/davec/.hermes/profiles/ollama/state.db`
- `/Users/davec/.hermes/profiles/personal/state.db`
- `/Users/davec/.hermes/profiles/ranch/state.db`
- `/Users/davec/.hermes/profiles/shop/state.db`
- `/Users/davec/.hermes/profiles/systems/state.db`

_Importance: 5 · Confidence: 1_
