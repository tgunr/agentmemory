---
type: CommandRun
title: Check sessions count displays and API limit handling in agentmemory
description: Terminal grep of src/viewer/index.html, src/triggers/api.ts, and recent git history in /Volumes/AI/agentmemory
resource: agentmemory://observation/obs_mrtmbwdt_5e2a52ddfed1
tags: ["viewer dashboard stat cards", "sessions API pagination limit validation", "session summaries", "agentmemory viewer", "commandrun"]
timestamp: 2026-07-20T19:29:19.021984+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 4
confidence: 1
---
# Summary

The agent inspected how session counts are displayed in the viewer dashboard and whether the sessions API supports pagination or limits. It confirmed the viewer renders total and active session counts and computes token estimates from session count, while the API only accepts an optional positive integer limit with no default found. Recent git history includes session eviction and summary-join changes relevant to session data shape.

## Facts
- src/viewer/index.html line 1429 renders a stat-card showing d.sessions.length as the Sessions value, with active count computed at line 1409 via filter(s.status === 'active').length.
- Lines 1445-1448 compute totalObs by summing s.observationCount per session and estInjected as d.sessions.length * tokenBudget; line 1513 handles the empty sessions case.
- Lines 2552-2562 render timeline toolbar via renderTimelineToolbar when a session exists and no timeline.sessionId is set; line 4012 builds session picker options including a default "— pick a session —".
- src/triggers/api.ts lines 398 and 417-420 define and validate body.limit as a positive integer, returning 400 with "limit must be a positive integer" when invalid; line 457 passes limit through to the handler.
- Git log shows recent commits: c675b1c (Hermes/Kilo session titles), bc450d9 (empty session eviction and consistent titling), a688e50 (join session summaries into GET /agentmemory/sessions, PR #882), and d861079 (merge upstream/main updates).
- Grep did not reveal a default limit or server-side slice/pagination applied to the sessions listing in api.ts; limit appears optional via body parameter.

## Concepts
- viewer dashboard stat cards
- sessions API pagination limit validation
- session summaries
- agentmemory viewer

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 4 · Confidence: 1_
