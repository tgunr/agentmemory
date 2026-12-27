---
type: FileRead
title: Viewed agentmemory-hermes-integration skill v1.3.0
description: Troubleshooting rules for AgentMemory + Hermes Agent integration
resource: agentmemory://observation/obs_mtg05fy0_e62a7c4cba7b
tags: ["AgentMemory integration", "Hermes Agent session management", "title sync", "secret resolution", "fileread"]
timestamp: 2026-08-30T16:06:50.610442+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 6
confidence: 1
---
# Summary

Viewed the agentmemory-hermes-integration skill documenting rules for secret resolution, session registration, title sync, and runtime health diagnostics. Key operational detail: the session/update route requires a rebuild and engine restart to take effect, and title resolution falls back from the default profile's state.db to the top-level state.db.

## Facts
- Skill: agentmemory-hermes-integration v1.3.0, author davec; tags: agentmemory, hermes, integration, troubleshooting, secrets, sessions
- Secret Resolution: native plugins must fall back to ~/.agentmemory/.env for AGENTMEMORY_SECRET if env var missing
- Session Registration: Hermes TUI session IDs (YYYYMMDD_HHMMSS_hash) must be POSTed to /agentmemory/session/start before observations
- Title Sync: title read from ~/.hermes/state.db; sent at start via session/start payload (summary + firstPrompt), on change via POST /agentmemory/session/update
- Route status fixed 2026-07-21: api::session::update registered in src/triggers/api.ts; requires rebuild (npm run build) + engine restart; verify via grep session/update in dist/index.mjs
- DB resolution: default profile resolves to ~/.hermes/profiles/default/state.db, falls back to ~/.hermes/state.db via _resolve_hermes_state_db
- User naming convention: title = current Hermes session title, else Kilo Code ("Kego") title; generic fallback only if neither
- Key ports: AgentMemory UI 3113, API configured in ~/.agentmemory/.env
- Profile Configuration Requirements section present (content truncated)

## Concepts
- AgentMemory integration
- Hermes Agent session management
- title sync
- secret resolution

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `~/.hermes/profiles/default/state.db`
- `src/triggers/api.ts`

_Importance: 6 · Confidence: 1_
