---
type: Search
title: Found session and diagnostic API endpoint registrations
description: Searched api.ts for api_path and registerFunction patterns
resource: agentmemory://observation/obs_mrtoj0ba_63db750e2fc4
tags: ["API endpoint registration", "SDK registerFunction", "HTTP triggers", "session management API", "diagnostics API", "search"]
timestamp: 2026-07-20T20:30:49.938232+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

A file search on api.ts revealed the SDK-registered HTTP endpoints for session management and diagnostics. The search matched 16 occurrences spanning registerFunction calls and trigger configs, showing both function_id strings and their corresponding api_path URLs. This maps out the existing session lifecycle and diagnostic API surface area.

## Facts
- File searched: /Volumes/AI/agentmemory/src/triggers/api.ts
- Total matches: 16 across lines 541-3035
- Session API paths found: /agentmemory/replay/sessions (GET), /agentmemory/session/start, /agentmemory/session/end, /agentmemory/session/commit, /agentmemory/session/by-commit, /agentmemory/sessions (GET), /agentmemory/branch/sessions (GET)
- Diagnostic API paths found: /agentmemory/diagnostics/followup, /agentmemory/diagnostics (POST via api::diagnose), /agentmemory/diagnostics/heal (POST via api::heal)
- Registered functions include api::session::start, api::session::end, api::session::commit, api::session::by-commit, api::sessions, api::diagnostic-followup

## Concepts
- API endpoint registration
- SDK registerFunction
- HTTP triggers
- session management API
- diagnostics API

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 4 · Confidence: 1_
