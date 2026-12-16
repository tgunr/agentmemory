---
type: FileRead
title: Read API Trigger Definitions
description: Inspecting http triggers in src/triggers/api.ts
resource: agentmemory://observation/obs_mtg0kpuj_55e2963b259e
tags: ["HTTP triggers", "API registration pattern", "Authentication middleware", "Function triggers", "fileread"]
timestamp: 2026-08-30T16:18:43.287631+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

The file contains the registration of HTTP-based API triggers for the agent memory system. These triggers expose functions like data import, export, and relationship management via POST requests.

## Facts
- API endpoints are registered using sdk.registerTrigger and sdk.registerFunction
- Endpoint /agentmemory/export (POST) maps to function api::export
- Endpoint /agentmemory/import (POST) maps to function api::import, which triggers mem::import
- Endpoint /agentmemory/relations (POST) maps to function api::relations, which triggers mem::relate
- All API functions implement checkAuth(req, secret) for security

## Concepts
- HTTP triggers
- API registration pattern
- Authentication middleware
- Function triggers

## Files
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 5 · Confidence: 1_
