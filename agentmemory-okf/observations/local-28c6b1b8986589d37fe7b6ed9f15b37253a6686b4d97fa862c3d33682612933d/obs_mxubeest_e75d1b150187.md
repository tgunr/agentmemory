---
type: Search
title: Located bearer_token helper and capabilities route registration
description: Search in hermes-agent for auth helper and capabilities endpoint wiring
resource: agentmemory://observation/obs_mxubeest_e75d1b150187
tags: ["bearer token authentication", "timing-safe secret comparison", "capabilities endpoint", "API server routing", "search"]
timestamp: 2026-12-19T11:09:20.621526+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

A grep across the hermes-agent codebase located the shared auth helpers and confirmed where the capabilities HTTP endpoint is wired. bearer_token and secrets_match live together in _shared.py, and api_server.py routes GET /v1/capabilities to _handle_capabilities.

## Facts
- bearer_token() defined in gateway/platforms/_shared.py at line 36, extracts token from "Authorization: Bearer <token>" header
- secrets_match() defined immediately after at line 41, provides timing-safe equality for secrets/signatures
- /v1/capabilities route registered in gateway/platforms/api_server.py at line 1525, handled by self._handle_capabilities

## Concepts
- bearer token authentication
- timing-safe secret comparison
- capabilities endpoint
- API server routing

## Files
- `gateway/platforms/_shared.py`
- `gateway/platforms/api_server.py`

_Importance: 4 · Confidence: 1_
