---
type: FileRead
title: Read viewer event delegation and replay controls
description: Read lines 3952-3991 of /Volumes/AI/agentmemory/src/viewer/index.html
resource: agentmemory://observation/obs_mrtmc8ys_0d8bc8c94b2c
tags: ["memory viewer UI", "event delegation", "session management", "replay playback controls", "audit detail toggling", "fileread"]
timestamp: 2026-07-20T19:29:35.326414+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 2
confidence: 1
---
# Summary

This read exposed the viewer's central UI event delegation logic, including session actions and replay playback controls. It is useful for understanding how user interactions in the memory viewer are routed to frontend functions.

## Facts
- Read /Volumes/AI/agentmemory/src/viewer/index.html with offset 3952 and limit 40, returning lines 3952-3991 and truncating further output.
- File metadata: total_lines 4210, file_size 201485, is_binary false.
- The section shows a delegated click handler using data-action attributes for select-session, end-session, summarize-session, toggle-audit, replay-select, replay-toggle-play, replay-step, replay-speed, replay-reset, replay-import, and replay-refresh.
- Handlers read data-session-id, data-audit-index, data-dir, and data-speed attributes and call corresponding functions: selectSession, endSession, summarizeSession, toggleAuditDetail, selectReplaySession, toggleReplayPlay, stepReplay, setReplaySpeed, resetReplay, runReplayImport, and refreshReplaySessions.
- A modal-overlay click listener begins near line 3991, indicating continued UI interaction setup after the replay controls.

## Concepts
- memory viewer UI
- event delegation
- session management
- replay playback controls
- audit detail toggling

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 2 · Confidence: 1_
