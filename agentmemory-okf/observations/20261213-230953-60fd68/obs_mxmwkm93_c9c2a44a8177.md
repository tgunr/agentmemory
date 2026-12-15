---
type: CommandRun
title: Inspect Hermes profiles and SQLite state
description: Checking Ollama and worker profile directories and session counts
resource: agentmemory://observation/obs_mxmwkm93_c9c2a44a8177
tags: ["SQLite database", "profile management", "Hermes profiles", "commandrun"]
timestamp: 2026-12-14T06:39:52.743341+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 3
confidence: 1
---
# Summary

The agent executed a shell script to list contents and check SQLite session counts for various Hermes profiles. This was done to audit the current state of the ollama and worker environments.

## Facts
- Profile 'ollama' contains state.db, logs, cache, and plugins.
- Profile 'ollama' has 0 sessions in state.db.
- Profile 'worker' is currently empty (total 0).
- Hermes profiles are located in $HOME/.hermes/profiles/

## Concepts
- SQLite database
- profile management
- Hermes profiles

## Files
- `$HOME/.hermes/profiles/ollama/state.db`

_Importance: 3 · Confidence: 1_
