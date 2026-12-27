---
type: CommandRun
title: Discovered api::import endpoint registration in api.ts
description: /Volumes/AI/agentmemory/src/triggers/api.ts lines 1395-1415
resource: agentmemory://observation/obs_mxvy0ip4_5dd12df0debe
tags: ["HTTP trigger registration", "API endpoint design", "memory import delegation", "agentmemory", "commandrun"]
timestamp: 2026-12-20T14:30:09.831084+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

The agent inspected the API trigger definitions in the agentmemory codebase and located the api::import HTTP endpoint. It confirms the endpoint accepts POST requests at /agentmemory/import, validates an exportData payload, and forwards it to the internal mem::import function. This establishes how external memory imports are wired into the system.

## Facts
- api::import function registered at line 1395 in /Volumes/AI/agentmemory/src/triggers/api.ts
- HTTP trigger at lines 1411-1415 configured with api_path "/agentmemory/import" and http_method "POST"
- Request body requires exportData; optional strategy field accepts "merge" | "replace" | "skip"
- Handler delegates to sdk.trigger({ function_id: "mem::import", payload: req.body })
- Returns 400 if exportData missing; returns 200 with trigger result on success
- Adjacent endpoints include api::relations (line 1417) and api::evolve (line 1439)

## Concepts
- HTTP trigger registration
- API endpoint design
- memory import delegation
- agentmemory

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 4 · Confidence: 1_
