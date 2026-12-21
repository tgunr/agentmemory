---
type: FileRead
title: Session list rendering logic in viewer index.html
description: Lines 2908-2957 of 4210-line HTML viewer file
resource: agentmemory://observation/obs_mrtmcsw2_b1c285962cbb
tags: ["session management UI", "JavaScript DOM rendering", "state management", "API data fetching", "fileread"]
timestamp: 2026-07-20T19:30:01.148986+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

Read a section of the viewer index.html file containing JavaScript functions for loading, rendering, and selecting sessions in a web UI. The code manages session state via API calls, displays a sorted session list with badges and metadata, and supports selecting a session to view details in a separate panel.

## Facts
- File path: /Volumes/AI/agentmemory/src/viewer/index.html
- Read lines 2908-2957 out of 4210 total lines; file size 201485 bytes
- loadSessions() async function fetches sessions via apiGet('sessions') and updates state.sessions.items
- renderSessions() sorts sessions by startedAt descending and renders session items with status badges
- Status badge mapping: active=badge-green, completed=badge-blue, other=badge-muted
- selectSession() toggles state.sessions.selectedId and re-renders
- renderSessionDetail() begins rendering a session detail panel

## Concepts
- session management UI
- JavaScript DOM rendering
- state management
- API data fetching

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 3 · Confidence: 1_
