---
type: Search
title: Grep for sessions sidebar API and showAllProfiles in desktop app
description: Searched .ts/.tsx files under ~/.hermes/hermes-agent/apps/desktop/src
resource: agentmemory://observation/obs_mvwrikh9_04239a0b05ca
tags: ["sessions sidebar API", "showAllProfiles", "multi-profile UI", "profile scope", "search"]
timestamp: 2026-10-31T18:56:36.136758+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 4
confidence: 1
---
# Summary

Ran a code search to locate references to the sessions sidebar API endpoint and the showAllProfiles multi-profile flag. The API is implemented in api/sessions.ts and stubbed across several test files, while showAllProfiles drives scoped vs all-profiles session rendering, profile tag visibility, and reorder gating in the chat sidebar component.

## Facts
- API endpoint /api/profiles/sessions/sidebar is defined in ./api/sessions.ts:337 with path `/api/profiles/sessions/sidebar?${params.toString()}`
- Endpoint is mocked/referenced in tests: use-gateway-boot.test.tsx:1959, browser-desktop-bridge-session-owner.test.ts:18/54, hermes.test.ts:79/87/137/237/264
- showAllProfiles is computed in ./app/chat/sidebar/index.tsx:520 as `multiProfile && profileScope === ALL_PROFILES`
- showAllProfiles gates session filtering, profile tag display, and project reordering across many lines in app/chat/sidebar/index.tsx (e.g. 597, 624, 815, 1118, 1387, 1754, 1957)

## Concepts
- sessions sidebar API
- showAllProfiles
- multi-profile UI
- profile scope

## Files
- `./api/sessions.ts`
- `./app/chat/sidebar/index.tsx`
- `./app/gateway/hooks/use-gateway-boot.test.tsx`
- `./lib/browser-desktop-bridge-session-owner.test.ts`
- `./hermes.test.ts`

_Importance: 4 · Confidence: 1_
