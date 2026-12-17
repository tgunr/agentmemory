---
type: CommandRun
title: Search for update check logic
description: Scanning codebase for references to hermes/update/check
resource: agentmemory://observation/obs_mxm9k46q_fb93991f3bc8
tags: ["API endpoint", "version management", "backend authority", "update check", "commandrun"]
timestamp: 2026-12-13T19:55:38.162710+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

The user executed a grep command to locate where the application checks for updates via the hermes/update/check endpoint. The results identify the API definition, the type definitions, and the store logic responsible for managing version authority.

## Facts
- The endpoint `GET /api/hermes/update/check` is used to fetch the backend's update state.
- `src/types/hermes.ts` defines the shape of the update check response.
- `src/api/system.ts` implements the API call with an optional `force` query parameter.
- `src/store/machine-versions.ts` treats the backend as the authority for versioning.
- `electron/connection-config.ts` contains a reference to the endpoint.

## Concepts
- API endpoint
- version management
- backend authority
- update check

## Files
- `src/types/hermes.ts`
- `src/api/system.ts`
- `src/store/machine-versions.ts`
- `electron/connection-config.ts`

_Importance: 5 · Confidence: 1_
