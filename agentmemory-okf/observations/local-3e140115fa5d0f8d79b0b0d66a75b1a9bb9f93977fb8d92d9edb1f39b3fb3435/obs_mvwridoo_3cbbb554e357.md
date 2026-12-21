---
type: CommandRun
title: Hermes sidebar API queried for all profile session counts
description: Starlette TestClient hit /api/profiles/sessions/sidebar with recents_profile=all
resource: agentmemory://observation/obs_mvwridoo_3cbbb554e357
tags: ["Starlette TestClient", "Hermes sidebar API", "session profiles", "commandrun"]
timestamp: 2026-10-31T18:56:27.332775+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 3
confidence: 1
---
# Summary

A diagnostic Python script was executed via Starlette's TestClient against the Hermes web server's /api/profiles/sessions/sidebar endpoint with recents_profile=all. It returned session counts broken down by profile for recents, cron, and messaging categories, plus token/cost usage and truncation flags per profile. This verifies sidebar API behavior and profile distribution across session categories.

## Facts
- recents: 58 sessions (38 default, 20 systems)
- cron: 50 sessions (42 default, 8 ollama)
- messaging: 21 sessions (8 ai, 8 cc, 4 default, 1 worker)
- errors empty; storage empty
- profiles_usage shows tokens and cost_usd per profile; some cost_usd values are negative
- profiles_truncated: default=True, ai=True, cc=True, designer=False, ollama=False, systems=False, worker=False
- Script written to /tmp/sidebar_all.py and run in /Users/davec/.hermes/hermes-agent venv

## Concepts
- Starlette TestClient
- Hermes sidebar API
- session profiles

## Files
- `/tmp/sidebar_all.py`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
