---
type: CommandRun
title: Fetched latest agent memories via local API
description: Python script read ~/.agentmemory/.env secret and queried localhost:3111/agentmemory/memories with Bearer auth
resource: agentmemory://observation/obs_mthlczfz_01de9e9eb8ad
tags: ["agent memory API", "HTTP Bearer authentication", ".env secret loading", "uv-printing", "white-oak", "commandrun"]
timestamp: 2026-08-31T18:48:20.587078+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

A Python script retrieved the AGENTMEMORY_SECRET from ~/.agentmemory/.env, called the local agent memory API at localhost:3111/agentmemory/memories with limit=3 and latest=true, and printed the response structure plus the first memory's details. This confirmed the API response schema and revealed a sample memory about UV printing on white oak.

## Facts
- Response top-level keys: limit, memories, offset, total
- First memory id: mem_mrmlwszp_70b56ec8edd6, type: fact, isLatest: true
- Memory concepts: uv-printing, white-oak, test
- Memory content: Love State test memory about white oak UV printing surface preparation with adhesion promoter
- Memory keys include: concepts, content, createdAt, files, id, isLatest, sessionIds, sourceObservationIds, strength, supersedes, title, type, updatedAt, version
- Authentication used Bearer token from AGENTMEMORY_SECRET in ~/.agentmemory/.env

## Concepts
- agent memory API
- HTTP Bearer authentication
- .env secret loading
- uv-printing
- white-oak

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
