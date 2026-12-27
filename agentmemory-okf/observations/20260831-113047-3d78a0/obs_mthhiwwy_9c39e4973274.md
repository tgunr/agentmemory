---
type: CommandRun
title: Abacus AI API key endpoint connectivity test
description: Terminal command testing two API endpoints with a redacted key
resource: agentmemory://observation/obs_mthhiwwy_9c39e4973274
tags: ["API key authentication", "HTTP status codes", "cURL endpoint testing", "Abacus AI API", "commandrun"]
timestamp: 2026-08-31T17:00:58.783937+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 3
confidence: 1
---
# Summary

Ran a diagnostic curl test against Abacus AI API endpoints to validate API key authentication. The key was only 3 characters long. The EU endpoint failed to connect (HTTP 000), while the US endpoint returned 403 Forbidden, indicating authentication failure or an invalid/truncated key.

## Facts
- KEY variable contained only 3 characters (likely truncated/placeholder)
- EU endpoint https://api.eu.abacus.ai/api/v1/listProjects with apiKey header returned HTTP 000 (connection failure)
- US endpoint https://api.abacus.ai/api/v1/listProjects with X-Api-Key header returned {"title": "403 Forbidden"} [403]
- Command exit code was 0 with no errors

## Concepts
- API key authentication
- HTTP status codes
- cURL endpoint testing
- Abacus AI API

_Importance: 3 · Confidence: 1_
