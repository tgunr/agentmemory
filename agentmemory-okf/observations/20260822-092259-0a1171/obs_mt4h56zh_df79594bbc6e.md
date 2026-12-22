---
type: CommandRun
title: Discovered multiple Hermes state.db files across profiles
description: Searched ~/.hermes for state.db files with max depth 5
resource: agentmemory://observation/obs_mt4h56zh_df79594bbc6e
tags: ["SQLite state database", "per-profile state management", "Hermes application data directory", "database snapshot rollback", "commandrun"]
timestamp: 2026-08-22T14:29:18.361141+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

A find command searched the Hermes application data directory for all state.db files within 5 levels of depth. The results reveal a distributed SQLite state structure with one database per user profile plus timestamped snapshots, indicating Hermes maintains per-profile state and supports pre-update snapshot/rollback functionality.

## Facts
- 12 state.db files were located under /Users/davec/.hermes/
- Databases exist in the root .hermes directory, state-snapshots, and profile subdirectories: personal, develop, ranch, shop, default, ai, cc, ollama, systems
- The ollama profile contains both an active state.db and a snapshot state.db dated 20260615-094159-pre-update
- A root snapshot exists at state-snapshots/20260616-162211-pre-update/state.db
- Command completed successfully with exit code 0

## Concepts
- SQLite state database
- per-profile state management
- Hermes application data directory
- database snapshot rollback

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/state-snapshots/20260616-162211-pre-update/state.db`
- `/Users/davec/.hermes/profiles/personal/state.db`
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/profiles/ranch/state.db`
- `/Users/davec/.hermes/profiles/shop/state.db`
- `/Users/davec/.hermes/profiles/default/state.db`
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/profiles/ollama/state.db`
- `/Users/davec/.hermes/profiles/ollama/state-snapshots/20260615-094159-pre-update/state.db`
- `/Users/davec/.hermes/profiles/systems/state.db`

_Importance: 5 · Confidence: 1_
