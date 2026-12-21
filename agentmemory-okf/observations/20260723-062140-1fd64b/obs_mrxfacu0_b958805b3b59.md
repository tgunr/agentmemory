---
type: CommandRun
title: Grep for api_path endpoints in agentmemory triggers
description: Searched /Volumes/AI/agentmemory/src/triggers/api.ts for API route patterns
resource: agentmemory://observation/obs_mrxfacu0_b958805b3b59
tags: ["HTTP trigger registration", "REST API endpoints", "agentmemory knowledge graph", "sdk.registerTrigger", "commandrun"]
timestamp: 2026-07-23T11:23:14.421287+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 4
confidence: 1
---
# Summary

A terminal grep command was executed to catalog HTTP API endpoints in the agentmemory triggers file. The search revealed REST routes organized by domain: observations, semantic, procedural, actions, crystals, lessons, and insights, all registered as HTTP triggers through the SDK. This maps the API surface area for the agent memory system.

## Facts
- Command searched api_path references filtered by lesson/crystal/semantic/action/insight/procedural/observation keywords
- Found observations endpoint at line 977: GET /agentmemory/observations
- Found semantic endpoint at line 2048: GET /agentmemory/semantic
- Found procedural endpoint at line 2062: GET /agentmemory/procedural
- Found actions endpoints at lines 2341-2426: POST /agentmemory/actions, POST /agentmemory/actions/update, GET /agentmemory/actions, GET /agentmemory/actions/get, POST /agentmemory/actions/edges
- Found crystals endpoints at lines 3044-3069: POST /agentmemory/crystals/create, GET /agentmemory/crystals, POST /agentmemory/crystals/auto
- Found lessons endpoints at lines 3179-3227: POST /agentmemory/lessons, GET /agentmemory/lessons, POST /agentmemory/lessons/search, POST /agentmemory/lessons/strengthen
- Found insights endpoints at lines 3283-3298: GET /agentmemory/insights, POST /agentmemory/insights/search
- All endpoints registered via sdk.registerTrigger with type "http"

## Concepts
- HTTP trigger registration
- REST API endpoints
- agentmemory knowledge graph
- sdk.registerTrigger

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 4 · Confidence: 1_
