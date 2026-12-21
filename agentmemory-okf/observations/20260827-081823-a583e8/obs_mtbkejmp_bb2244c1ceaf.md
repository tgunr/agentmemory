---
type: FileRead
title: AgentMemory-Hermes integration skill viewed
description: skill_view for agentmemory-hermes-integration
resource: agentmemory://observation/obs_mtbkejmp_bb2244c1ceaf
tags: ["AgentMemory integration", "Hermes Agent", "session registration", "secret resolution", "title sync", "API route", "fileread"]
timestamp: 2026-08-27T13:34:56.730564+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 3
confidence: 1
---
# Summary

The agent loaded the agentmemory-hermes-integration skill, which documents integration rules between AgentMemory and the Hermes Agent. It covers mandatory secret resolution with ~/.agentmemory/.env fallback, explicit session registration via POST /agentmemory/session/start, title sync from Hermes state.db, and the build/restart steps needed to activate the session/update API route.

## Facts
- Skill: agentmemory-hermes-integration v1.3.0 by davec; tags: agentmemory, hermes, integration, troubleshooting, secrets, sessions
- Secret resolution: load AGENTMEMORY_SECRET from os.environ, fall back to parsing ~/.agentmemory/.env, else report a clear error before any API call
- Session registration: Hermes session IDs must be explicitly registered via POST /agentmemory/session/start before sending observations, otherwise they are orphaned and invisible in the UI viewer (port 3113)
- Title sync: title sent in session/start payload is stored as summary + firstPrompt; session/update route (fixed 2026-07-21 in src/triggers/api.ts) accepts {sessionId, title?} and writes summary + firstPrompt (slice 200)
- Deploy requires: cd /Volumes/AI/agentmanagement && npm run build, then Terminal.app restart block (chat shell is write-guarded for pkill/launchctl); verify via grep -oE 'session/[a-zA-Z_-]+' dist/index.mjs includes session/update

## Concepts
- AgentMemory integration
- Hermes Agent
- session registration
- secret resolution
- title sync
- API route

## Files
- `src/triggers/api.ts`
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `/Volumes/AI/agentmemory`

_Importance: 3 · Confidence: 1_
