---
type: discovery
title: Inspect Hermes profile storage and usage
description: Analyzing SQLite database and session file sizes across different profiles
resource: agentmemory://observation/obs_mxmuz3ub_77c64554bbe8
tags: ["SQLite database inspection", "profile storage management", "session history", "discovery"]
timestamp: 2026-12-14T05:55:09.491601+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 3
confidence: 1
---
# Summary

The user executed a shell script via Python to audit the storage footprint and message counts of various Hermes profiles. This provides insight into the scale of historical data and session activity across different agent personas.

## Facts
- Profiles inspected: ai, cc, designer, worker, ollama
- The 'ai' profile is the largest with 26,291 messages and a 278MB state.db
- The 'ollama' profile has significant session storage (173MB)
- Data is stored in $HOME/.hermes/profiles/<profile>/

## Concepts
- SQLite database inspection
- profile storage management
- session history

## Files
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/profiles/designer/state.db`
- `/Users/davec/.hermes/profiles/worker/state.db`
- `/Users/davec/.hermes/profiles/ollama/state.db`

_Importance: 3 · Confidence: 1_
