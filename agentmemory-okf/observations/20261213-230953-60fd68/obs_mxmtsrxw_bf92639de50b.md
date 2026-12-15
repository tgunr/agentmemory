---
type: discovery
title: Hermes Profile State Audit
description: Scanning SQLite session databases across Hermes profiles
resource: agentmemory://observation/obs_mxmtsrxw_bf92639de50b
tags: ["SQLite state management", "Hermes profiles", "session history", "profile discovery", "discovery"]
timestamp: 2026-12-14T05:22:14.516272+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

Executed a shell script to iterate through Hermes profile directories and query their respective state.db SQLite databases. This revealed the session counts and recent session titles for each profile, providing insight into the user's history and profile usage.

## Facts
- Detected multiple Hermes profiles in $HOME/.hermes/profiles/
- Profiles include: ai, cc, default, designer, ollama, systems, and worker
- The 'ai' profile contains 103 sessions; 'ollama' contains 136 sessions; the main home directory contains 1114 sessions
- Session data is stored in SQLite databases named state.db within each profile path

## Concepts
- SQLite state management
- Hermes profiles
- session history
- profile discovery

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/profiles/ollama/state.db`
- `/Users/davec/.hermes/profiles/systems/state.db`

_Importance: 4 · Confidence: 1_
