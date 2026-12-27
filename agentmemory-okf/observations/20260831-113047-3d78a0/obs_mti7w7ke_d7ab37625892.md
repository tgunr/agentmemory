---
type: CommandRun
title: Abacus AI API calls returned 403 Invalid API Key
description: Terminal curl requests to https://api.abacus.ai/api/v1 with masked API key
resource: agentmemory://observation/obs_mti7w7ke_d7ab37625892
tags: ["API authentication", "REST API", "curl", "security scan", "API キー認証", "commandrun"]
timestamp: 2026-09-01T05:19:09.130406+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list deployments, describe a project, and list projects via the Abacus AI REST API using curl. All three calls failed with 403 Invalid API Key, indicating the provided credentials were not authorized. A security scan flagged the command for a schemeless URL context and piping curl output directly to python3, but the command was auto-approved.

## Facts
- Three Abacus AI API endpoints were called: listDeployments (no params), describeProject?projectId=1503feb448, listProjects
- All requests returned HTTP 403 with error "Invalid API Key" and errorType "GenericPermissionDeniedError"
- API key in command was masked as ***
- Security scan flagged MEDIUM schemeless URL and HIGH pipe to interpreter (curl | python3)
- Command was auto-approved by smart approval despite security flags

## Concepts
- API authentication
- REST API
- curl
- security scan
- API キー認証

_Importance: 4 · Confidence: 1_
