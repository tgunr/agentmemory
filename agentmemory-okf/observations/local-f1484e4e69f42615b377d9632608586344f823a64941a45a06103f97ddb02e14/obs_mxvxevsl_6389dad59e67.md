---
type: Observation
title: Skill view: agentmemory-hermes-integration v1.4.0
description: Retrieved integration rules documentation for AgentMemory-Hermes sync
resource: agentmemory://observation/obs_mxvxevsl_6389dad59e67
tags: ["AgentMemory-Hermes integration", "session registration POST /agentmemory/session/start", "title sync api::session::update", "secret resolution AGENTMEMORY_SECRET", "observation"]
timestamp: 2026-12-20T14:13:20.369914+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Viewed the agentmemory-hermes-integration skill content, which documents rules for syncing Hermes TUI sessions with AgentMemory: secret resolution with .env fallback, mandatory session registration via POST /agentmemory/session/start before observations, title sync at start and on change via the api::session::update route (requiring a rebuild and restart), Hermes state.db resolution with fallback, and the Kego/Kilo Code naming convention. This matters because orphaned sessions and missing titles prevent observations from appearing in the AgentMemory UI on port 3113.

## Facts
- Skill name: agentmemory-hermes-integration, version 1.4.0, author davec
- Secret resolution: check os.environ AGENTMEMORY_SECRET first, fallback to parsing ~/.agentmemory/.env, report clear error if neither yields a value
- Session registration: Hermes session IDs must be explicitly registered via POST /agentmemory/session/start before sending observations, otherwise they are orphaned
- Title sync: title sent at session/start as summary + firstPrompt; on change via POST /agentmemory/session/update with {sessionId, title?}
- api::session::update route is registered in src/triggers/api.ts (after api::session::end); requires npm run build and engine restart to take effect
- DB resolution: HERMES_STATE_DB resolves to ~/.hermes/profiles/default/state.db then falls back to ~/.hermes/state.db via _resolve_hermes_state_db
- User naming convention: title = Hermes session title, else Kilo Code (Kego) title, generic fallback only if neither exists
- Key ports: AgentMemory UI on port 3113; AgentMemory API configured in ~/.agentmemory/.env
- Tags: agentmemory, hermes, integration, troubleshooting, secrets, sessions

## Concepts
- AgentMemory-Hermes integration
- session registration POST /agentmemory/session/start
- title sync api::session::update
- secret resolution AGENTMEMORY_SECRET

## Files
- `src/triggers/api.ts`
- `~/.agentmemory/.env`
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
