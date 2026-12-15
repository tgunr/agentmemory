---
type: FileRead
title: Read agentmemory README.md
description: Examining API endpoint and security documentation
resource: agentmemory://observation/obs_mruhuk0i_e8847d2008df
tags: ["REST API", "Bearer authentication", "Mesh synchronization", "Localhost binding", "fileread"]
timestamp: 2026-07-21T10:11:37.551068+00:00
source: agentmemory
session_id: 20260719_031412_a3a58a
importance: 4
confidence: 1
---
# Summary

The agent read a portion of the README.md file to identify API connectivity details and security requirements. This information is critical for configuring communication with the agentmemory service.

## Facts
- The REST API provides 131 endpoints on port 3111
- The API binds to 127.0.0.1 by default
- Protected endpoints require Bearer token via AGENTMEMORY_SECRET
- Mesh sync endpoints require AGENTMEMORY_SECRET on both peers

## Concepts
- REST API
- Bearer authentication
- Mesh synchronization
- Localhost binding

## Files
- `/Volumes/AI/agentmemory/README.md`

_Importance: 4 · Confidence: 1_
