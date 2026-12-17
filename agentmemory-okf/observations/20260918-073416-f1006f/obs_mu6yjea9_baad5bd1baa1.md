---
type: discovery
title: AgentMemory Hermes Integration Rules
description: Integration guide for session registration, secret resolution, and title sync
resource: agentmemory://observation/obs_mu6yjea9_baad5bd1baa1
tags: ["session registration", "secret resolution", "title synchronization", "environment variable fallback", "AgentMemory", "Hermes Agent", "Kego", "discovery"]
timestamp: 2026-09-18T12:51:29.164526+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 7
confidence: 1
---
# Summary

Discovered technical requirements and troubleshooting rules for integrating AgentMemory with the Hermes Agent. This includes critical steps for session management, environment variable fallbacks, and the mechanism for synchronizing session titles between Hermes and the AgentMemory UI.

## Facts
- Secret resolution: Fallback to `~/.agentmemory/.env` if `AGENTMEMORY_SECRET` is missing from env.
- Session registration: Must call `POST /agentmemory/session/start` with custom Hermes session IDs to avoid orphaned sessions.
- Title sync: Uses `POST /agentmemory/session/update` to update titles in the UI; requires `api::session::update` route in `src/triggers/api.ts`.
- Title resolution: Fallback logic moves from `~/.hermes/profiles/default/state.db` to `~/.hermes/state.db`.
- User naming convention: Title = Hermes session title, or "Kego" (nickname for Kilo Code) if no session title exists.
- Ports: AgentMemory UI is on port 3113.

## Concepts
- session registration
- secret resolution
- title synchronization
- environment variable fallback
- AgentMemory
- Hermes Agent
- Kego

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `src/triggers/api.ts`

_Importance: 7 · Confidence: 1_
