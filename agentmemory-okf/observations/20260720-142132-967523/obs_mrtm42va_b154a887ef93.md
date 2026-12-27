---
type: CommandRun
title: Grep sessions/fetch/API references in viewer index.html
description: Searched src/viewer/index.html for session, fetch, and /agentmemory/ references
resource: agentmemory://observation/obs_mrtm42va_b154a887ef93
tags: ["REST API", "fetch API", "sessions state management", "viewer frontend", "commandrun"]
timestamp: 2026-07-20T19:23:14.179254+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

Grep of src/viewer/index.html revealed the viewer's REST API integration pattern: all API calls are prefixed with /agentmemory/ and made via fetch. Session data is loaded through apiGet('sessions') and stored in multiple state slices (dashboard, sessions, replay). This establishes how the frontend communicates with the agentmemory backend and manages session state across tabs.

## Facts
- Line 1251 constructs API URLs as REST + '/agentmemory/' + path
- Line 1258 performs the actual fetch call with constructed URL and options
- Line 1359 calls apiGet('sessions') to load session data
- Line 1123 initializes dashboard state with sessions array
- Line 1127 initializes sessions state with loaded, items, selectedId fields
- Line 1134 initializes replay state with sessions array and playback fields
- Line 1342 handles 'sessions' tab by calling loadSessions() if not loaded
- Lines 2548-2549 fetch sessions for timeline rendering via apiGet('sessions')

## Concepts
- REST API
- fetch API
- sessions state management
- viewer frontend

## Files
- `src/viewer/index.html`

_Importance: 5 · Confidence: 1_
