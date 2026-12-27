---
type: Observation
title: Viewer tab empty but dashboard populated — hermes-service-debugging skill
description: references/viewer-tab-empty-but-dashboard-populated.md
resource: agentmemory://observation/obs_mrtmyc8u_daa8e9cd998f
tags: ["viewer tab loader null fetch", "API endpoint kv.list retry", "dist/index.mjs tsdown build", "hermes-service-debugging", "observation"]
timestamp: 2026-07-20T19:46:46.011371+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-service-debugging skill document describing why viewer tabs can appear empty while the dashboard remains populated. The issue stems from tab loaders treating transient null API responses as permanently empty due to a loaded=true guard, while the dashboard self-heals via WebSocket. The document provides a two-layer fix and ship/build distinctions for HTML versus API changes.

## Facts
- Symptom: a tab (e.g. Sessions) shows "No sessions"/blank while the dashboard stat shows N for the same data; both call GET /agentmemory/sessions which is healthy.
- Root cause: tab loader treats a null fetch as empty, sets state.sessions.loaded = true, permanently blocking re-fetch via if (!state.X.loaded) guard.
- api() at src/viewer/index.html:1249 returns null on any non-200/network/timeout, swallowing the error; dashboard self-heals via WebSocket re-fetch but tab loader does not.
- Fix layer 1: viewer tab loader must not trust null fetch as empty; set loaded = false and show retry UI instead of [].
- Fix layer 2: API endpoint api::sessions in src/triggers/api.ts should retry kv.list(KV.sessions) before trusting empty, and fall back to base session on failed kv.get(KV.summaries).
- Endpoint fans out N parallel kv.get(KV.summaries) lookups (one per session), making it fragile under load.
- Viewer HTML served directly from src/viewer/index.html via loadViewerTemplate candidate 1 in dist/index.mjs; HTML edits are live on reload, no npm run build needed.
- REST API runs from dist/index.mjs (tsdown build); .ts edits require npm run build + restart via launchctl kickstart -k gui/$(id -u)/com.github.agentmemory.
- Verify API directly at http://localhost:3111/agentmemory/sessions and via viewer proxy at http://localhost:3113/agentmemory/sessions.

## Concepts
- viewer tab loader null fetch
- API endpoint kv.list retry
- dist/index.mjs tsdown build
- hermes-service-debugging

## Files
- `references/viewer-tab-empty-but-dashboard-populated.md`

_Importance: 5 · Confidence: 1_
