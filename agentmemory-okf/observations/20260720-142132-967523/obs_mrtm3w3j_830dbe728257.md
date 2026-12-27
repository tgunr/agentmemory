---
type: CommandRun
title: Grep session references in src/triggers/api.ts
description: Ran grep on /Volumes/AI/agentmemory/src/triggers/api.ts to find session-related code
resource: agentmemory://observation/obs_mrtm3w3j_830dbe728257
tags: ["session management API", "HTTP trigger functions", "key-value store (KV.sessions)", "sesión lifecycle", "commandrun"]
timestamp: 2026-07-20T19:23:05.404418+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

Searched src/triggers/api.ts for session-related code to understand the session management API surface. Found registered trigger functions for replaying sessions, starting sessions, ending sessions, and committing sessions, all backed by a KV.sessions store with sessionId validation.

## Facts
- File src/triggers/api.ts imports resolveSessionTitle from ../state/hermes-sessions.js at line 6
- Function api::replay::sessions at line 527 lists sessions from KV.sessions via GET /agentmemory/replay/sessions
- Function api::session::start at line 590 creates a session via POST /agentmemory/session/start, validates sessionId/project/cwd, stores session in KV.sessions, and calls mem::context
- Function api::session::end at line 656 ends a session via POST /agentmemory/session/end, updates KV.sessions, and fans out event::session::stopped
- Function api::session::commit at line 718 handles session commit, adding sessionId to a session set
- Session validation uses asNonEmptyString(body.sessionId) and returns 400 errors for missing required fields

## Concepts
- session management API
- HTTP trigger functions
- key-value store (KV.sessions)
- sesión lifecycle

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 5 · Confidence: 1_
