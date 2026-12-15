---
type: discovery
title: Inspect Hermes state databases
description: Exploring SQLite schemas and session data across profiles
resource: agentmemory://observation/obs_mxmtsu81_e9e99bbeb81b
tags: ["SQLite schema", "JSON extraction", "Hermes profiles", "database inspection", "discovery"]
timestamp: 2026-12-14T05:22:17.473704+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent executed a shell script to iterate through Hermes profile directories and inspect the schema of the 'state.db' SQLite files. This was done to understand the structure of session data and how different profiles are managed.

## Facts
- Hermes stores state in SQLite databases located in ~/.hermes and ~/.hermes/profiles/*
- The 'sessions' table includes columns: source, model, model_config, cost_source, handoff_platform, profile_name, title_source, transport_profile, and created_source
- Profiles identified include: 'ai', 'cc', 'default', and 'designer'
- Schema uses JSON extraction for model_config indexing

## Concepts
- SQLite schema
- JSON extraction
- Hermes profiles
- database inspection

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/ai/state.db`
- `~/.hermes/profiles/cc/state.db`
- `~/.hermes/profiles/designer/state.db`

_Importance: 5 · Confidence: 1_
