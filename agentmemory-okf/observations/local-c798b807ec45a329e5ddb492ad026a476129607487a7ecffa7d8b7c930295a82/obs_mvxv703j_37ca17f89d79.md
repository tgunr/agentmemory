---
type: discovery
title: Inspect Hermes Profile SQLite Databases
description: Probing systems and cc profiles for session state and admissions
resource: agentmemory://observation/obs_mvxv703j_37ca17f89d79
tags: ["sqlite database schema", "session state management", "profile management", "Hermes profiles", "discovery"]
timestamp: 2026-11-01T13:27:21.143151+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 5
confidence: 1
---
# Summary

The agent executed a Python script to audit the schema and contents of the Hermes profile SQLite databases. This revealed the structure of session admissions and runtime epochs across different profiles, identifying key columns for session tracking.

## Facts
- Inspected ~/.hermes/profiles/systems/state.db and ~/.hermes/profiles/cc/state.db
- systems profile contains session_admissions data with columns: seq, admission_id, request_id, principal_id, target_session_id, lineage_json, payload_json, payload_digest, intent, status, outcome, owner_epoch, generation
- systems profile runtime_epoch is currently at epoch 119
- cc profile is largely empty compared to systems profile
- session_turn_leases uses conversation_id instead of session_id

## Concepts
- sqlite database schema
- session state management
- profile management
- Hermes profiles

## Files
- `~/.hermes/profiles/systems/state.db`
- `~/.hermes/profiles/cc/state.db`

_Importance: 5 · Confidence: 1_
