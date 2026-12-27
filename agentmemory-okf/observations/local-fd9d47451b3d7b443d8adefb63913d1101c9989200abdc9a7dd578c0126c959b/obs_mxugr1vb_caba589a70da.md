---
type: discovery
title: AgentMemory-Hermes integration skill rules documented
description: skill_view output for agentmemory-hermes-integration v1.4.0 by davec
resource: agentmemory://observation/obs_mxugr1vb_caba589a70da
tags: ["AgentMemory-Hermes integration", "Session registration API", "Title sync", "Environment variable fallback", "API rebuild and restart", "discovery"]
timestamp: 2026-12-19T13:39:08.471458+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

The agent viewed the agentmemory-hermes-integration skill, which documents integration rules for syncing Hermes TUI with AgentMemory. The skill covers secret resolution with .env fallback, mandatory session registration before observations, and bidirectional title sync between Hermes state.db and the AgentMemory UI (port 3113). The session/update API route requires a rebuild and restart, with verification via dist/index.mjs.

## Facts
- Skill name: agentmemory-hermes-integration, version 1.4.0, author davec, tags: agentmemory, hermes, integration, troubleshooting, secrets, sessions
- AGENTMEMORY_SECRET must be loaded from os.environ first, then fall back to parsing ~/.agentmemory/.env, with a clear error reported if neither yields a value
- Hermes session IDs (YYYYMMDD_HHMMSS_hash) must be registered via POST /agentmemory/session/start before sending observations, otherwise they are orphaned and invisible in the AgentMemory UI on port 3113
- Title sync sends Hermes session title via session/start payload title field (stored as summary + firstPrompt) and via POST /agentmemory/session/update with {sessionId, title?}
- api::session::update route is registered in src/triggers/api.ts after api::session::end, requires npm run build and engine restart to take effect, verified by grep for session/update in dist/index.mjs
- HERMES_STATE_DB resolves to ~/.hermes/profiles/default/state.db then falls back to ~/.hermes/state.db; AM session.id matches Hermes sessions.id directly
- User naming convention: title = current Hermes session title, else Kilo Code ("Kego") title, generic fallback only if neither exists

## Concepts
- AgentMemory-Hermes integration
- Session registration API
- Title sync
- Environment variable fallback
- API rebuild and restart

## Files
- `src/triggers/api.ts`
- `dist/index.mjs`
- `~/.agentmemory/.env`
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
