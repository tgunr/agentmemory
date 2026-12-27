---
type: Search
title: Locate MissingKey and require_key implementations
description: grep for MissingKey class and require_key method in freefall server code
resource: agentmemory://observation/obs_mxw0w1bd_5f7d5248d291
tags: ["API key management", "MissingKey exception", "require_key validation", "search"]
timestamp: 2026-12-20T15:50:39.529494+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A grep located the MissingKey exception class in dispatch.py and the require_key helper in session.py. require_key resolves the vendor for a spec and raises MissingKey with the relevant environment variable name when no API key is configured for that vendor.

## Facts
- MissingKey class defined in src/freefall/server/dispatch.py around line 229
- MissingKey subclass of ValueError, takes vendor, env name, and platform arguments
- require_key method defined in src/freefall/server/session.py around line 1087
- require_key imports _key_vendor from ..cli, resolves vendor from spec, checks cfg.api_key(vendor) is None
- When key missing, raises MissingKey(vendor, envs[0], self.platform) using configured env names or default VENDOR_API_KEY

## Concepts
- API key management
- MissingKey exception
- require_key validation

## Files
- `src/freefall/server/dispatch.py`
- `src/freefall/server/session.py`

_Importance: 3 · Confidence: 1_
