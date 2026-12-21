---
type: discovery
title: AgentMemory Hermes Integration skill documented
description: Viewed skill autonomous-ai-agents/agentmemory-hermes-integration v1.3.0 by davec
resource: agentmemory://observation/obs_mtsw5l4a_fc6971c1d834
tags: ["AgentMemory Hermes integration", "Session registration API", "Title sync", "Secret resolution", "agentmemory hermes", "discovery"]
timestamp: 2026-09-08T16:35:59.140901+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 5
confidence: 1
---
# Summary

Viewed the AgentMemory Hermes Integration skill documentation which defines rules for session registration, title sync, secret resolution, and runtime health diagnostics between Hermes Agent and AgentMemory. Key integration points include POST /agentmemory/session/start to avoid orphaned sessions, title sync via ~/.hermes/state.db with the session/update API route requiring a build and restart, and AGENTMEMORY_SECRET fallback loading from ~/.agentmemory/.env to prevent 401 errors.

## Facts
- Skill name: agentmemory-hermes-integration, version 1.3.0, author davec, tags: agentmemory, hermes, integration, troubleshooting, secrets, sessions
- Secret resolution: AGENTMEMORY_SECRET must load from os.environ first, then fall back to parsing ~/.agentmemory/.env; report clear error if missing before API call
- Session registration: custom Hermes session IDs (YYYYMMDD_HHMMSS_hash) must be registered via POST /agentmemory/session/start before sending observations, else they are orphaned and invisible in UI viewer (port 3113)
- Title sync: title read from ~/.hermes/state.db sent at session/start (stored as summary + firstPrompt) and on change via POST /agentmemory/session/update with {sessionId, title?}
- api::session::update route registered in src/triggers/api.ts after api::session::end; requires npm run build + engine restart to take effect; verify via grep session/update in dist/index.mjs
- HERMES_STATE_DB resolution: default profile copy maps to ~/.hermes/profiles/default/state.db (often 0-byte), falls back to ~/.hermes/state.db via _resolve_hermes_state_db
- AM session.id == Hermes sessions.id for direct state.db key match; naming convention: Hermes session title else Kego (Kilo Code nickname) else generic fallback
- Backfill script: /tmp/hermes_verify_am_title_backfill.py with APPLY=1 fixes historical (none) rows; proof reference: references/title-sync-stuck-active.md
- Content truncated mid-section 4 (Profile Configuration Requirements)

## Concepts
- AgentMemory Hermes integration
- Session registration API
- Title sync
- Secret resolution
- agentmemory hermes

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `~/.hermes/profiles/default/state.db`
- `src/triggers/api.ts`
- `dist/index.mjs`
- `/tmp/hermes_verify_am_title_backfill.py`
- `references/title-sync-stuck-active.md`

_Importance: 5 · Confidence: 1_
