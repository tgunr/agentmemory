---
type: CommandRun
title: Check local LLM API availability
description: Verifying models endpoint on localhost:8001
resource: agentmemory://observation/obs_mufmpv4t_1f309f993d33
tags: ["REST API", "localhost connectivity", "connection refused", "LLM server", "commandrun"]
timestamp: 2026-09-24T14:30:31.130666+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 3
confidence: 1
---
# Summary

The user attempted to verify the availability of a local model server by querying the models endpoint. The request failed with a connection refused error, indicating the server is not active on port 8001.

## Facts
- Attempted to curl http://localhost:8001/v1/models
- Connection refused on both IPv6 (::1) and IPv4 (127.0.0.1)
- The service expected at port 8001 is currently not running or not reachable

## Concepts
- REST API
- localhost connectivity
- connection refused
- LLM server

_Importance: 3 · Confidence: 1_
