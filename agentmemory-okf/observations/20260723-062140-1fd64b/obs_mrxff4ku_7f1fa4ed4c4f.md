---
type: file_edit
title: Update debugging guide for viewer dashboard
description: Patching references/viewer-dashboard-stuck-at-zero.md
resource: agentmemory://observation/obs_mrxff4ku_7f1fa4ed4c4f
tags: ["agent memory debugging", "REST API vs Proxy", "circuit breaker pattern", "memory crystallization", "authentication pitfalls", "file_edit"]
timestamp: 2026-07-23T11:26:57.002598+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 5
confidence: 1
---
# Summary

Updated the troubleshooting documentation to explain why memory tabs might appear empty and how to correctly debug via the REST API instead of the viewer proxy. This prevents common mistakes where developers mistake HTML responses for empty JSON data.

## Facts
- Derived memory tabs (Lessons, Crystals, Actions, etc.) often show zero records by design.
- Lessons require explicit POST /agentmemory/lessons or mem::lesson-save calls.
- Crystals require status=done actions and explicit crystallization calls; auto-crystallize is not on a boot timer.
- Debugging should be done via REST port 3111 with Bearer token, not the viewer proxy (3113) due to 10s timeout caps.
- Port 3113 returns HTML shell; unauthenticated curls to 3113 return HTML instead of JSON, causing false empty results.
- Circuit breaker status can be checked at /agentmemory/health.

## Concepts
- agent memory debugging
- REST API vs Proxy
- circuit breaker pattern
- memory crystallization
- authentication pitfalls

## Files
- `references/viewer-dashboard-stuck-at-zero.md`

_Importance: 5 · Confidence: 1_
