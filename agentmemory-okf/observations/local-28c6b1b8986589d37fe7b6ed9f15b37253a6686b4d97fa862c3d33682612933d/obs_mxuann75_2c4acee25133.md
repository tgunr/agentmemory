---
type: FileRead
title: Read api_server.py auth methods
description: Inspected lines 1375-1405 of gateway/platforms/api_server.py
resource: agentmemory://observation/obs_mxuann75_2c4acee25133
tags: ["API authentication", "Bearer token", "profile-scoped API key", "fail-closed auth", "fileread"]
timestamp: 2026-12-19T10:48:31.793339+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

Inspected a slice of api_server.py focused on authentication. The code implements profile-aware API key validation: the default listener may operate without a key for tests or manual wiring, while named profiles fail closed, and configured keys must match the supplied Bearer token.

## Facts
- `_auth_failed_response()` returns a 401 JSON response with `gateway_auth_failed`.
- `_check_auth()` uses `_api_request_profile` and `_expected_api_key()` to validate requests.
- If no expected key is configured, only the default profile is allowed unauthenticated; named profiles fail closed with 401.
- When an expected key exists, it is compared using `secrets_match` against the request's Bearer token.
- The same slice includes `_normalize_callback_platform()`, which lowercases input, replaces hyphens with underscores, and validates against `[a-z0-9_]+`.

## Concepts
- API authentication
- Bearer token
- profile-scoped API key
- fail-closed auth

## Files
- `~/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 4 · Confidence: 1_
