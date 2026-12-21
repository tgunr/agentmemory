---
type: Observation
title: agentmemory-hermes-integration skill viewed
description: Tool: skill_view
resource: agentmemory://observation/obs_mtsvy552_69bd7f74829f
tags: ["AgentMemory Hermes integration", "session registration", "title sync", "secret resolution", "observation"]
timestamp: 2026-09-08T16:30:11.819075+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 4
confidence: 1
---
# Summary

The agent retrieved the agentmemory-hermes-integration skill document containing integration rules between AgentMemory and the Hermes Agent. The document specifies mandatory session registration before sending observations, title synchronization from Hermes state.db, secret resolution fallbacks, and that API route changes require a rebuild and restart to activate.

## Facts
- Skill name: agentmemory-hermes-integration, version 1.3.0, author davec
- Tags: agentmemory, hermes, integration, troubleshooting, secrets, sessions
- AGENTMEMORY_SECRET must be loaded from os.environ first, then fallback to parsing ~/.agentmemory/.env, else report a clear error before API calls
- Hermes session IDs (e.g., YYYYMMDD_HHMMSS_hash) must be registered via POST /agentmemory/session/start before observations, otherwise they are orphaned and invisible in the UI viewer on port 3113
- Title sync reads from ~/.hermes/state.db and sends title in session/start payload stored as summary + firstPrompt; on change via POST /agentmemory/session/update with {sessionId, title?}
- api::session::update route is registered in src/triggers/api.ts after api::session::end; requires npm run build and engine restart to take effect; verify via grep -oE 'session/[a-zA-Z_-]+' dist/index.mjs must include session/update
- HERMES_STATE_DB default profile resolves to ~/.hermes/profiles/default/state.db and falls back to top-level ~/.hermes/state.db via _resolve_hermes_state_db
- Title precedence: current Hermes session title, else Kego (Kilo Code nickname) title, else generic fallback; AM session.id == Hermes sessions.id for direct state.db key match

## Concepts
- AgentMemory Hermes integration
- session registration
- title sync
- secret resolution

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `src/triggers/api.ts`
- `dist/index.mjs`

_Importance: 4 · Confidence: 1_
