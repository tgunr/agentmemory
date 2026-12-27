---
type: Search
title: Search "sessions" in agentmemory triggers api.ts
description: 127 matches found in /Volumes/AI/agentmemory/src/triggers/api.ts; results truncated
resource: agentmemory://observation/obs_mrtm3v98_b32e93a7a9a4
tags: ["sessions API", "KV storage", "SDK function registration", "HTTP trigger", "session lifecycle", "keyed lock", "search"]
timestamp: 2026-07-20T19:23:04.314030+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 2
confidence: 1
---
# Summary

A search of the agentmemory HTTP trigger API file revealed many references to session storage and lifecycle handling. The findings show session replay listing, title resolution, start/end persistence, and per-session locking, which are relevant to understanding how sessions are tracked and exposed via the API.

## Facts
- Search for pattern "sessions" in /Volumes/AI/agentmemory/src/triggers/api.ts returned 127 matches, truncated output.
- api.ts imports resolveSessionTitle from ../state/hermes-sessions.js and uses KV.sessions with StateKV/kv for session storage.
- Registers SDK function "api::replay::sessions" as HTTP GET at /agentmemory/replay/sessions; it calls kv.list<Session>(KV.sessions), sorts by startedAt descending (localeCompare), and returns { success: true, sessions }.
- Session creation prefers the Hermes/Kilo session title, falling back to a hook-supplied title, then first user prompt/project name; stored via kv.set(KV.sessions, sessionId, session).
- Session completion updates KV.sessions with endedAt (new Date().toISOString()) and status "completed" via kv.update.
- Commit SHA updates for a session are guarded by withKeyedLock(`session:${sessionId}`, ...) reading the session and merging session.commitShas.

## Concepts
- sessions API
- KV storage
- SDK function registration
- HTTP trigger
- session lifecycle
- keyed lock

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 2 · Confidence: 1_
