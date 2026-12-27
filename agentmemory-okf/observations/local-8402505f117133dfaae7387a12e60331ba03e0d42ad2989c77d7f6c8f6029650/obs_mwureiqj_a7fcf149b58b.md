---
type: FileRead
title: Viewed agentmemory-hermes-integration skill (v1.4.0)
description: AgentMemory-Hermes integration rules: secret resolution, session registration, title sync
resource: agentmemory://observation/obs_mwureiqj_a7fcf149b58b
tags: ["AgentMemory", "Hermes integration", "secret resolution", "session registration", "title sync", "session update route", "fileread"]
timestamp: 2026-11-24T13:57:37.243525+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

The skill_view call retrieved the agentmemory-hermes-integration skill documenting integration rules between AgentMemory and Hermes. It covers robust secret resolution, mandatory session registration, title synchronization from Hermes state.db, and the session/update route that requires a rebuild and engine restart. Output was truncated, so later sections were not captured.

## Facts
- Skill version 1.4.0 by davec; tags: agentmemory, hermes, integration, troubleshooting, secrets, sessions
- Native plugins must load AGENTMEMORY_SECRET from ~/.agentmemory/.env as fallback if env var missing to avoid 401 Unauthorized
- Hermes TUI session IDs (YYYYMMDD_HHMMSS_hash) must be registered via POST /agentmemory/session/start before sending observations
- Title sync reads title from ~/.hermes/state.db; sent at session start (payload title) and on change via POST /agentmemory/session/update
- api::session::update registered in src/triggers/api.ts after api::session::end (fixed 2026-07-21); requires rebuild + engine restart to take effect
- AgentMemory UI port 3113; API configured in ~/.agentmemory/.env
- Skill content was truncated during retrieval

## Concepts
- AgentMemory
- Hermes integration
- secret resolution
- session registration
- title sync
- session update route

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `src/triggers/api.ts`

_Importance: 5 · Confidence: 1_
