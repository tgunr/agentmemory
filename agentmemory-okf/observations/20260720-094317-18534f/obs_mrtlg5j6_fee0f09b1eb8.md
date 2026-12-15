---
type: CommandRun
title: Probe core API routes and viewer port
description: Verifying endpoint stability and data integrity
resource: agentmemory://observation/obs_mrtlg5j6_fee0f09b1eb8
tags: ["API health check", "REST endpoint probing", "HTTP status codes", "commandrun"]
timestamp: 2026-07-20T19:04:37.886730+00:00
source: agentmemory
session_id: 20260720_094317_18534f
importance: 5
confidence: 1
---
# Summary

The agent performed a health check across the core API and viewer ports to verify system stability. While most routes are functional, the observations endpoint is failing with a 400 error, which requires investigation.

## Facts
- API port 3111: livez (200), health (200), sessions (200), observations (400), memories (200), facets/stats (200)
- Viewer port 3113: sessions (200), health (200)
- The /agentmemory/observations endpoint is currently returning a 400 Bad Request
- The sessions endpoint successfully returns a JSON array of session objects

## Concepts
- API health check
- REST endpoint probing
- HTTP status codes

## Files
- `/agentmemory/observations`
- `/agentmemory/sessions`

_Importance: 5 · Confidence: 1_
