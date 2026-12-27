---
type: FileRead
title: AgentMemory-Hermes integration skill documentation
description: Version 1.4.0 by davec; upstream sync and provider rules
resource: agentmemory://observation/obs_mwus3jb9_1b75bf0860bc
tags: ["agentmemory integration", "Hermes session management", "title sync", "secret resolution", "session registration", "fileread"]
timestamp: 2026-11-24T14:17:04.389519+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 6
confidence: 1
---
# Summary

Retrieved the agentmemory-hermes-integration skill (v1.4.0) documenting secret resolution, session registration, and title sync rules. Key operational details include the /session/update route registration requiring a rebuild and restart, DB path fallback behavior, and the user's title naming convention preferring Hermes then Kilo Code ("Kego") titles.

## Facts
- Native plugins must load AGENTMEMORY_SECRET from os.environ first, then fall back to parsing ~/.agentmemory/.env
- Hermes TUI custom session IDs (e.g. YYYYMMDD_HHMMSS_hash) must be registered via POST /agentmemory/session/start before sending observations
- Title sync reads from ~/.hermes/state.db and sends at start in session/start payload as summary + firstPrompt
- Title changes sent via POST /agentmemory/session/update with {sessionId, title}
- api::session::update registered in src/triggers/api.ts after api::session::end; requires rebuild (npm run build) + engine restart
- Verify route with grep -oE 'session/[a-zA-Z_-]+' dist/index.mjs → must include session/update
- DB resolution: default profile path ~/.hermes/profiles/default/state.db (often empty) falls back to top-level ~/.hermes/state.db
- User naming convention: title = current Hermes session title, else Kilo Code ("Kego") title, generic fallback only if neither
- AM session.id == Hermes sessions.id for direct state.db key match
- AgentMemory UI on port 3113; API configured in ~/.agentmemory/.env

## Concepts
- agentmemory integration
- Hermes session management
- title sync
- secret resolution
- session registration

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `src/triggers/api.ts`
- `dist/index.mjs`

_Importance: 6 · Confidence: 1_
