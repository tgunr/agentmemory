---
type: Observation
title: AgentMemory Hermes Integration skill viewed
description: skill_view for agentmemory-hermes-integration v1.3.0 by davec
resource: agentmemory://observation/obs_mu73x9nd_73c8dffadf2b
tags: ["AgentMemory Hermes integration", "session registration", "title sync", "secret resolution", "API route registration", "observation"]
timestamp: 2026-09-18T15:22:14.405407+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

The agent viewed the agentmemory-hermes-integration skill document, which defines troubleshooting rules for integrating AgentMemory with the Hermes Agent. The document covers secret resolution fallback, mandatory session registration before observation submission, title synchronization between Hermes and AgentMemory, and profile configuration requirements, including rebuild and restart steps for the session/update API route.

## Facts
- Skill name: agentmemory-hermes-integration, version 1.3.0, author davec
- Tags: agentmemory, hermes, integration, troubleshooting, secrets, sessions
- AGENTMEMORY_SECRET must be checked in os.environ first, then parsed from ~/.agentmemory/.env as fallback, with a clear error reported if neither yields a value
- Hermes session IDs must be registered via POST /agentmemory/session/start before sending observations, otherwise they are orphaned and invisible in the AgentMemory UI on port 3113
- Title sync sends title in session/start payload (stored as summary + firstPrompt) and via POST /agentmemory/session/update with {sessionId, title} on change
- api::session::update route is registered in src/triggers/api.ts after api::session::end; requires npm run build and engine restart to take effect; verify with grep -oE 'session/[a-zA-Z_-]+' dist/index.mjs
- HERMES_STATE_DB resolution: default profile maps to ~/.hermes/profiles/default/state.db, falls back to ~/.hermes/state.db via _resolve_hermes_state_db
- Title precedence: current Hermes session title, else Kilo Code ("Kego") title, else generic fallback; AM session.id matches Hermes sessions.id directly
- Title backfill script: /tmp/hermes_verify_am_title_backfill.py with APPLY=1

## Concepts
- AgentMemory Hermes integration
- session registration
- title sync
- secret resolution
- API route registration

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `~/.hermes/profiles/default/state.db`
- `src/triggers/api.ts`
- `/Volumes/AI/agentmemory`
- `dist/index.mjs`
- `/tmp/hermes_verify_am_title_backfill.py`
- `references/title-sync-stuck-active.md`

_Importance: 5 · Confidence: 1_
