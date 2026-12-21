---
type: CommandRun
title: Sidebar API probe returns 200 but crashes on title slicing
description: POST tool call executing Python probe against hermes web server
resource: agentmemory://observation/obs_mvwrhftp_9096e05171a8
tags: ["Starlette TestClient", "sidebar sessions API", "TypeError slice handling", "commandrun"]
timestamp: 2026-10-31T18:55:43.447060+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 4
confidence: 1
---
# Summary

A probe script was executed to test the sidebar sessions API endpoint. The HTTP request succeeded quickly (200 OK, 60ms, 224KB response), but response processing crashed with a TypeError when attempting to slice title values, indicating the title field may contain non-string types or the data structure differs from the assumed schema.

## Facts
- GET /api/profiles/sessions/sidebar returned HTTP 200 in 0.06s with 224264 bytes
- TestClient used with session auth header (_SESSION_HEADER_NAME / _SESSION_TOKEN)
- Code crashed at line 17 with TypeError: unhashable type: 'slice'
- Error occurred processing (x.get("title") or "")[:25] for sidebar items
- Response JSON includes top-level keys: recents, cron, messaging, errors, storage, failed
- Query params excluded many integrations: acp, cron, kanban, oneshot, telegram, discord, slack, email, sms, webhook, weixin, wecom, qqbot, etc.
- Probe script written to /tmp/sidebar_probe.py and executed via hermes agent .venv

## Concepts
- Starlette TestClient
- sidebar sessions API
- TypeError slice handling

## Files
- `/tmp/sidebar_probe.py`

_Importance: 4 · Confidence: 1_
