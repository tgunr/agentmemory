---
type: FileRead
title: Read AgentMemory Hermes Integration SKILL.md
description: Read /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md
resource: agentmemory://observation/obs_mu72wgje_d9c3ae94eb9c
tags: ["AgentMemory Hermes integration", "session registration", "title sync", "secret resolution", "fileread"]
timestamp: 2026-09-18T14:53:37.078199+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Read the AgentMemory Hermes Integration skill documentation which defines rules for secret resolution, session registration, title sync, and profile configuration. The document specifies that native plugins must load AGENTMEMORY_SECRET as a fallback, custom Hermes session IDs must be explicitly registered before sending observations, and title sync requires the api::session::update route which needs a rebuild and restart to take effect.

## Facts
- File path: /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md
- Skill name: agentmemory-hermes-integration, version 1.3.0, author davec
- Secret Resolution: AGENTMEMORY_SECRET loaded from os.environ first, fallback to ~/.agentmemory/.env, clear error if neither yields value
- Session Registration: custom session IDs (YYYYMMDD_HHMMSS_hash) must be registered via POST /agentmemory/session/start before sending observations to avoid orphaned sessions
- Title Sync: title read from ~/.hermes/state.db, sent at session start via payload[\"title\"] and on change via POST /agentmemory/session/update with {sessionId, title?}; AM session.id == Hermes sessions.id
- api::session::update route registered in src/triggers/api.ts after api::session::end, requires npm run build in /Volumes/AI/agentmemory and engine restart
- DB resolution: default profile resolves HERMES_STATE_DB to ~/.hermes/profiles/default/state.db, falls back to ~/.hermes/state.db via _resolve_hermes_state_db
- Key ports: AgentMemory UI port 3113, AgentMemory API configured in ~/.agentmemory/.env
- User naming convention: title = current Hermes session title, else Kilo Code (\"Kego\") title, generic fallback only if neither exists

## Concepts
- AgentMemory Hermes integration
- session registration
- title sync
- secret resolution

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`

_Importance: 5 · Confidence: 1_
