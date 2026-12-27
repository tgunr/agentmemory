---
type: Search
title: MOA model API functions in desktop models.ts
description: Search for moa in the desktop API model layer
resource: agentmemory://observation/obs_muuvcmh8_f65519533b65
tags: ["MOA model configuration", "TypeScript API client", "hermesApi", "profile-scoped API requests", "search"]
timestamp: 2026-10-05T06:28:42.570817+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

A search of the desktop TypeScript API model file surfaced MOA-related model configuration functions. The main matches show retrieval and saving of MOA model configuration through hermesApi, with profile scoping applied. This is useful for understanding the desktop client's MOA configuration endpoints.

## Facts
- Searched for the pattern moa in /Users/davec/.hermes/hermes-agent/apps/desktop/src/api/models.ts with context 4, limit 30, and content output mode.
- The search reported total_count 18.
- The displayed excerpt shows MOA-related code around lines 104-121, including getMoaModels and saveMoaModels.
- getMoaModels accepts an optional profile that can be null or a string and calls hermesApi with the profile-scoped path /api/model/moa, returning a Promise of MoaConfigResponse.
- saveMoaModels accepts an optional profile that can be null or a string and calls hermesApi with the same profile-scoped /api/model/moa path, using PUT and a body, returning a Promise of a MoaConfigResponse with an ok boolean.

## Concepts
- MOA model configuration
- TypeScript API client
- hermesApi
- profile-scoped API requests

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/api/models.ts`

_Importance: 3 · Confidence: 1_
