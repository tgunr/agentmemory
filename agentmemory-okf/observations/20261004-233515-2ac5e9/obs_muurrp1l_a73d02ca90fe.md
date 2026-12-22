---
type: discovery
title: agentmemory-hermes-integration skill viewed
description: Hermes Agent integration troubleshooting rules
resource: agentmemory://observation/obs_muurrp1l_a73d02ca90fe
tags: ["AgentMemory Hermes integration", "session registration", "secret resolution", "title sync", "discovery"]
timestamp: 2026-10-05T04:48:27.270312+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

The agent viewed the agentmemory-hermes-integration skill, which documents troubleshooting and integration rules between AgentMemory and Hermes Agent. Key rules include secret resolution with ~/.agentmemory/.env fallback, mandatory session registration via POST /agentmemory/session/start before observations, and title sync stored as summary + firstPrompt with a session/update route requiring rebuild and engine restart to take effect.

## Facts
- Skill: agentmemory-hermes-integration, version 1.3.0, author davec
- Tags: agentmemory, hermes, integration, troubleshooting, secrets, sessions
- AGENTMEMORY_SECRET must load from os.environ first, fall back to parsing ~/.agentmemory/.env, else report a clear error before API calls
- Custom Hermes session IDs must be registered via POST /agentmemory/session/start before sending observations, otherwise they are orphaned
- Title is stored on the AM session as summary + firstPrompt; session/update accepts {sessionId, title?} and resolves via resolveSessionTitle
- AgentMemory UI runs on port 3113; API configured in ~/.agentmemory/.env
- session/update route fix requires npm run build in /Volumes/AI/agentmemory then Terminal.app restart block §11.9
- HERMES_STATE_DB resolves to ~/.hermes/profiles/default/state.db then falls back to ~/.hermes/state.db

## Concepts
- AgentMemory Hermes integration
- session registration
- secret resolution
- title sync

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `src/triggers/api.ts`
- `dist/index.mjs`

_Importance: 5 · Confidence: 1_
