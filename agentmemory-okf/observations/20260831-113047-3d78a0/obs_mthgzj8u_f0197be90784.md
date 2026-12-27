---
type: CommandRun
title: Abacus.AI API endpoint probing with apiKey header
description: Terminal curl tests against multiple api.abacus.ai paths
resource: agentmemory://observation/obs_mthgzj8u_f0197be90784
tags: ["API endpoint discovery", "HTTP status code probing", "API key authentication", "commandrun"]
timestamp: 2026-08-31T16:45:54.597468+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

A terminal command probed four Abacus.AI API paths using an apiKey header. Three paths returned 404 HTML marketing pages, while /api/v1/listProjects returned a 403 JSON error indicating the endpoint exists but the provided API key is invalid. This confirms /api/v1 is the real API base path for Abacus.AI.

## Facts
- GET /v1/listProjects with apiKey header returned HTTP 404 and an HTML marketing page
- GET /api/v1/listProjects with apiKey header returned HTTP 403 JSON: {"success": false, "error": "Invalid API Key", "errorType": "GenericPermissionDeniedError"}
- GET /v1 and /listProjects with apiKey header both returned HTTP 404 HTML marketing pages
- The actual API base path is /api/v1; other paths serve the public marketing site
- API key value was redacted as *** in the command input

## Concepts
- API endpoint discovery
- HTTP status code probing
- API key authentication

## Files
- `/tmp/a1.json`
- `/tmp/a2.json`
- `/tmp/a3.json`
- `/tmp/a4.json`

_Importance: 4 · Confidence: 1_
