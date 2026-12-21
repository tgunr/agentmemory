---
type: CommandRun
title: Sidebar API probe for default and ollama profiles
description: Executed /tmp/sidebar_probe2.py via hermes-tools terminal in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mvwrhlhm_b0916b6148df
tags: ["Starlette TestClient", "sidebar sessions API", "Hermes web server", "session profile filtering", "commandrun"]
timestamp: 2026-10-31T18:55:50.791630+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 5
confidence: 1
---
# Summary

A Starlette TestClient probe queried the sidebar sessions API for the default and ollama profiles to inspect response shape and session counts. Both calls succeeded with empty error lists; default returned 53 recent sessions and ollama returned 38, each row exposing 68 fields covering metadata, tokens, costs, and transport info. This confirms the endpoint structure and profile filtering behavior for sidebar rendering.

## Facts
- Probed GET /api/profiles/sessions/sidebar with session auth header _SESSION_HEADER_NAME / _SESSION_TOKEN
- Profiles tested: default and ollama; both returned HTTP 200
- default profile: 224264 bytes response, 53 recents rows, 0 errors
- ollama profile: 147955 bytes response, 38 recents rows, 0 errors
- Response top-level keys: recents, cron, messaging, errors, storage
- Each recents row has 68 keys including id, profile, title, model, input_tokens, output_tokens, actual_cost_usd, created_source, last_active, etc.
- Script source path: /Users/davec/.hermes/hermes-agent; probe written to /tmp/sidebar_probe2.py

## Concepts
- Starlette TestClient
- sidebar sessions API
- Hermes web server
- session profile filtering

## Files
- `/tmp/sidebar_probe2.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server.py`

_Importance: 5 · Confidence: 1_
