---
type: FileRead
title: Read agentmemory viewer sessions view (index.html lines 2905-2990)
description: Vanilla JS SPA viewer for agentmemory sessions and observations
resource: agentmemory://observation/obs_mrtm4kib_b724b174662e
tags: ["vanilla JavaScript SPA", "sessions viewer", "REST API fetch via apiGet", "observations aggregation", "status badge styling", "fileread"]
timestamp: 2026-07-20T19:23:37.039978+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

The read covers the session list and detail rendering logic of the agentmemory web viewer. This client talks to a local API endpoints ("sessions", "observations") and maintains selection state in a global `state` object. Understanding this helps when extending or debugging the viewer's sessions UI and its data mapping.

## Facts
- Reading /Volumes/AI/agentmemory/src/viewer/index.html at offset 2905, limit 90 (output truncated around line 2979).
- loadSessions() calls apiGet('sessions'), stores result.sessions in state.sessions.items, sets state.sessions.loaded = true, then calls renderSessions(); it shows a "Loading sessions..." placeholder first.
- renderSessions() copies and sorts items by startedAt descending using localeCompare, builds a .session-list, and shows an empty-state with folder icon (🗒) and text "No sessions" when empty.
- Each session row shows sessionDisplayName(s), a status badge (active → badge-green, completed → badge-blue, otherwise badge-muted), a preview from firstPrompt || summary truncated to 140 chars via esc()/truncate(), and meta with shortSessionId(s,12), formatTime(startedAt), observationCount, and model.
- Rows have data-action="select-session" and data-session-id; selectSession() toggles state.sessions.selectedId (null on second click), re-renders, and calls renderSessionDetail() if an id is selected.
- renderSessionDetail() fetches apiGet('observations?sessionId=' + encodeURIComponent(id)), shows "Loading session details…" in #session-detail, and aggregates typeCounts (o.type || o.hookType || 'other'), toolCounts (o.title || o.toolName, excluding conversation types), a file Set from o.files, and firstPromptFromObs from o.userPrompt or conversation narrative.

## Concepts
- vanilla JavaScript SPA
- sessions viewer
- REST API fetch via apiGet
- observations aggregation
- status badge styling

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 3 · Confidence: 1_
