---
type: Search
title: Search for consolidate API paths in triggers/api.ts
description: Searched file for api_path containing summary or consolidat patterns
resource: agentmemory://observation/obs_mrtoiwdq_f4b6e2c4c2b4
tags: ["API path search", "consolidate endpoint", "agent memory triggers", "search"]
timestamp: 2026-07-20T20:30:44.842723+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

Searched the API triggers file for consolidate-related endpoint paths and found two matches: a POST endpoint at /agentmemory/consolidate on line 1095 and an entry at /agentmemory/consolidate-pipeline on line 1685. These likely represent consolidation pipeline operations within the agent memory system.

## Facts
- Pattern searched: api_path.*summary|api_path.*consolidat
- File searched: /Volumes/AI/agentmemory/src/triggers/api.ts
- Total matches: 2
- Match 1 (line 1095): config: { api_path: "/agentmemory/consolidate", http_method: "POST" }
- Match 2 (line 1685): api_path: "/agentmemory/consolidate-pipeline"

## Concepts
- API path search
- consolidate endpoint
- agent memory triggers

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 3 · Confidence: 1_
