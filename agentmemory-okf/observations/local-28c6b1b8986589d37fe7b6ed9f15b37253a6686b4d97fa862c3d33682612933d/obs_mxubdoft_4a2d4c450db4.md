---
type: Search
title: Search for session header length and auth helpers in gateway
description: Looked for _MAX_SESSION_HEADER_LEN, bearer_token, and _handle_create_run
resource: agentmemory://observation/obs_mxubdoft_4a2d4c450db4
tags: ["session header", "API server auth", "grep search", "search"]
timestamp: 2026-12-19T11:08:46.457191+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 2
confidence: 1
---
# Summary

A grep search confirmed the max session header length constant (256) in api_server.py. The other searches for bearer_token helpers and run creation handlers returned no results, suggesting those may live in different files or use different naming.

## Facts
- _MAX_SESSION_HEADER_LEN = 256 found at line 1564 in api_server.py
- No bearer_token definitions found in searched files
- No _handle_create_run matches found in api_server_runs.py

## Concepts
- session header
- API server auth
- grep search

## Files
- `~/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 2 · Confidence: 1_
