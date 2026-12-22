---
type: discovery
title: AgentMemory Hermes Integration Rules v1.3.0
description: Skill view output for agentmemory-hermes-integration
resource: agentmemory://observation/obs_mtsvn1hf_d076773a0af1
tags: ["AgentMemory Hermes integration", "session registration", "title sync", "secret resolution", "API endpoints", "discovery"]
timestamp: 2026-09-08T16:21:33.875910+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 5
confidence: 1
---
# Summary

Viewed the agentmemory-hermes-integration skill documentation which defines rules for integrating AgentMemory with the Hermes Agent. Covers secret resolution fallback, mandatory session registration before observations, title synchronization at start and on change, and profile configuration requirements. Key technical details include API endpoints, file paths, build/restart requirements, and verification steps.

## Facts
- Skill name: agentmemory-hermes-integration, version 1.3.0, author davec
- Tags: agentmemory, hermes, integration, troubleshooting, secrets, sessions
- Secret resolution: check os.environ first, fall back to parsing ~/.agentmemory/.env for AGENTMEMORY_SECRET, report clear error if neither yields value
- Session registration: POST /agentmemory/session/start with session ID + metadata before sending observations to avoid orphaned sessions
- Title sync: title sent at start via session/start payload (stored as summary + firstPrompt), on change via POST /agentmemory/session/update with {sessionId, title?}
- api::session::update route registered in src/triggers/api.ts after api::session::end, requires npm run build and engine restart to take effect
- HERMES_STATE_DB resolves to ~/.hermes/profiles/default/state.db then falls back to top-level ~/.hermes/state.db via _resolve_hermes_state_db
- AM session.id == Hermes sessions.id for direct state.db key match
- AgentMemory UI port: 3113; AgentMemory API configured in ~/.agentmemory/.env
- Verification: grep -oE 'session/[a-zA-Z_-]+' dist/index.mjs must include session/update

## Concepts
- AgentMemory Hermes integration
- session registration
- title sync
- secret resolution
- API endpoints

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `~/.hermes/profiles/default/state.db`
- `src/triggers/api.ts`
- `dist/index.mjs`

_Importance: 5 · Confidence: 1_
