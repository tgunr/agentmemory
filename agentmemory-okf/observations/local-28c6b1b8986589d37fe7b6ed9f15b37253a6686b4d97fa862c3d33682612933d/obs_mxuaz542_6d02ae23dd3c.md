---
type: FileRead
title: Read api_server.py session creation and handlers
description: Lines 2542-2600 of platforms/api_server.py
resource: agentmemory://observation/obs_mxuaz542_6d02ae23dd3c
tags: ["session creation", "browser_model_lock", "exclusive session", "API endpoints", "fileread"]
timestamp: 2026-12-19T10:57:28.226186+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

Read a section of api_server.py covering session creation with exclusive locking, browser_model_lock configuration, and error handling for existing/deleted/conflicted sessions, plus GET and PATCH session endpoint implementations. This reveals how the gateway manages session lifecycle and durable sidebar flags.

## Facts
- File read: ~/.hermes/hermes-agent/gateway/platforms/api_server.py, lines 2542-2600 via sed
- POST session creation checks lock_error, cleans runtime model id, builds model_config with browser_model_lock (provider, model, model_options, route_source, confirmed, updated_at)
- Session creation uses store.aio.sessions.create_exclusive; handles SessionExists (409), RetiredSessionError (409 session_deleted), TitleConflict/CanonicalTitleLocked (400 invalid_title)
- Returns 201 with hermes.session object on success
- GET /api/sessions/{session_id} and PATCH /api/sessions/{session_id} handlers shown; PATCH supports title, end_reason, pinned, archived, hidden, unread fields

## Concepts
- session creation
- browser_model_lock
- exclusive session
- API endpoints

## Files
- `~/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 4 · Confidence: 1_
