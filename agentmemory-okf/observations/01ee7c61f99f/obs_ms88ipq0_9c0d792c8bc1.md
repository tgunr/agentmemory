---
type: FileRead
title: Read API routes implementation
description: Inspecting route handlers in api/routes.py
resource: agentmemory://observation/obs_ms88ipq0_9c0d792c8bc1
tags: ["API routing", "Profile scoping", "Dynamic configuration reloading", "Git integration", "fileread"]
timestamp: 2026-07-31T00:59:14.994145+00:00
source: agentmemory
session_id: 01ee7c61f99f
importance: 4
confidence: 1
---
# Summary

The user read a large segment of the API routing logic. This reveals how different resources like projects, workspaces, and git status are handled and how profile isolation and configuration reloading are managed.

## Facts
- The /api/projects endpoint implements profile scoping logic.
- Projects can be filtered by active profile or returned as an aggregate if ?all_profiles=1 is used.
- The /api/personalities endpoint reloads config from config.yaml to reflect changes without a server restart.
- Routes include /api/workspaces, /api/sessions/search, /api/git/status, and /api/escape/list.

## Concepts
- API routing
- Profile scoping
- Dynamic configuration reloading
- Git integration

## Files
- `/Users/davec/hermes-webui/api/routes.py`

_Importance: 4 · Confidence: 1_
