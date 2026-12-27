---
type: CommandRun
title: Abacus AI API authentication test returns 403 Forbidden
description: Terminal curl tests against https://api.abacus.ai/api/v1/listProjects
resource: agentmemory://observation/obs_mthh123q_95a63dacf2bd
tags: ["API authentication", "HTTP 403 Forbidden", "Abacus AI API", "API key transmission methods", "commandrun"]
timestamp: 2026-08-31T16:47:05.697208+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

Ran three curl probes against the Abacus AI listProjects endpoint using different API key delivery mechanisms (JSON body, query string, custom header). Every attempt was rejected with 403 Forbidden, indicating the supplied key is invalid, missing required scopes, or the endpoint expects a different authentication scheme. This matters because it rules out simple key-transport issues and points to credentials or endpoint configuration as the blocker.

## Facts
- Three authentication methods tested: POST JSON body with apiKey, GET query parameter ?apiKey=, and header api-key
- All three requests returned HTTP 403 with response body {"title": "403 Forbidden"}
- API key value was masked as *** in the command input
- Response bodies saved to /tmp/c1.json, /tmp/c2.json, /tmp/c3.json
- Exit code 0, no shell error reported

## Concepts
- API authentication
- HTTP 403 Forbidden
- Abacus AI API
- API key transmission methods

## Files
- `/tmp/c1.json`
- `/tmp/c2.json`
- `/tmp/c3.json`

_Importance: 5 · Confidence: 1_
