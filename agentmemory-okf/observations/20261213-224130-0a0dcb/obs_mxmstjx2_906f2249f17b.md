---
type: discovery
title: AgentMemory-Hermes Integration Rules
description: Reviewing integration logic for secret resolution, session registration, and title sync
resource: agentmemory://observation/obs_mxmstjx2_906f2249f17b
tags: ["Secret Resolution", "Session Registration", "Title Sync", "AgentMemory-Hermes integration", "Kego", "discovery"]
timestamp: 2026-12-14T04:54:51.158567+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 7
confidence: 1
---
# Summary

The user retrieved the integration rules for AgentMemory-Hermes. This document outlines critical procedures for secret management, session lifecycle handling, and how session titles are synchronized between Hermes and the AgentMemory UI.

## Facts
- Secret Resolution: Fallback to `~/.agentmemory/.env` for `AGENTMEMORY_SECRET` if `os.environ` is empty.
- Session Registration: Custom session IDs must be registered via `POST /agentmemory/session/start` to avoid orphaned sessions in UI (port 3113).
- Title Sync: Titles are read from `~/.hermes/state.db` and sent via `session/start` or updated via `POST /agentmemory/session/update`.
- Title Fallback Convention: Use current Hermes session title, else "Kego" (Kilo Code nickname), else generic fallback.
- API Route: `api::session::update` is located in `src/triggers/api.ts` and requires a rebuild/restart to take effect.

## Concepts
- Secret Resolution
- Session Registration
- Title Sync
- AgentMemory-Hermes integration
- Kego

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `src/triggers/api.ts`

_Importance: 7 · Confidence: 1_
