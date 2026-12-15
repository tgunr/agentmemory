---
type: discovery
title: AgentMemory-Hermes Integration Rules
description: Technical documentation for session registration and secret resolution
resource: agentmemory://observation/obs_mthfw5d3_ea2b8a15b32e
tags: ["secret resolution", "session registration", "title sync", "AgentMemory", "Hermes Agent", "Kego", "discovery"]
timestamp: 2026-08-31T16:15:17.024324+00:00
source: agentmemory
session_id: 20260831_111457_408851
importance: 7
confidence: 1
---
# Summary

Discovered the integration protocol between AgentMemory and Hermes. It details critical flows for secret resolution, mandatory session registration to avoid orphaned observations, and the mechanism for syncing session titles from Hermes's SQLite database.

## Facts
- Secret fallback: Must check `os.environ` then `~/.agentmemory/.env` for `AGENTMEMORY_SECRET`.
- Session registration: Custom Hermes IDs (YYYYMMDD_HHMMSS_hash) must be registered via `POST /agentmemory/session/start`.
- Title sync: Uses `POST /agentmemory/session/update` to prevent generic `(none)` display in UI.
- Title source: Reads from `~/.hermes/state.db` or `~/.hermes/profiles/default/state.db`.
- UI Port: AgentMemory UI runs on port 3113.
- API update: `api::session::update` requires a rebuild (`npm run build`) and engine restart.

## Concepts
- secret resolution
- session registration
- title sync
- AgentMemory
- Hermes Agent
- Kego

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `~/.hermes/profiles/default/state.db`

_Importance: 7 · Confidence: 1_
