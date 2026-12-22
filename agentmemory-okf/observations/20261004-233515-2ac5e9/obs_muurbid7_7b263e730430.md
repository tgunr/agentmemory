---
type: discovery
title: agentmemory-hermes-integration skill viewed
description: skill_view returned integration rules for AgentMemory and Hermes Agent
resource: agentmemory://observation/obs_muurbid7_7b263e730430
tags: ["AgentMemory Hermes integration", "session registration", "title sync", "secret resolution", "discovery"]
timestamp: 2026-10-05T04:35:52.115913+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the agentmemory-hermes-integration skill documenting the integration contract between AgentMemory and the Hermes Agent. It specifies secret resolution with .env fallback, mandatory session registration before sending observations, and title synchronization through the session/update endpoint that required a code fix and rebuild. This defines the runtime behavior Hermes plugins must implement to avoid 401 errors and orphaned sessions.

## Facts
- Skill name: agentmemory-hermes-integration, version 1.3.0, author davec
- Tags: agentmemory, hermes, integration, troubleshooting, secrets, sessions
- AGENTMEMORY_SECRET must be loaded from os.environ first, then ~/.agentmemory/.env fallback, to avoid 401 Unauthorized errors
- Hermes session IDs (YYYYMMDD_HHMMSS_hash) must be registered via POST /agentmemory/session/start before observations are sent, otherwise they are orphaned and invisible in the AgentMemory UI on port 3113
- Title sync sends title in session/start payload (stored as summary + firstPrompt) and on change via POST /agentmemory/session/update with {sessionId, title?}
- api::session::update route was fixed 2026-07-21 in src/triggers/api.ts; requires npm run build and engine restart to take effect; verified via grep for session/update in dist/index.mjs
- AM session.id matches Hermes sessions.id directly; title convention prefers Hermes session title, else Kilo Code ("Kego") title, then generic fallback

## Concepts
- AgentMemory Hermes integration
- session registration
- title sync
- secret resolution

## Files
- `agentmemory-hermes-integration`

_Importance: 5 · Confidence: 1_
