---
type: discovery
title: Investigating authentication and session files
description: Scanning ~/.hermes directory for security-related tokens and configurations
resource: agentmemory://observation/obs_mvwrdqwp_4d69b337e0d0
tags: ["authentication storage", "session management", "credential handling", "auth.json", "discovery"]
timestamp: 2026-10-31T18:52:51.189453+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 5
confidence: 1
---
# Summary

The agent performed a targeted scan of the ~/.hermes directory and electron application source code to identify where session tokens and authentication credentials are stored. The search for hardcoded tokens in the electron build files returned no results, and auth.json structure was inspected.

## Facts
- ~/.hermes/auth.json contains keys: version, providers, credential_pool, updated_at, active_provider
- Directories 'mcp-tokens' and 'sessions' exist in ~/.hermes/
- No occurrences of SESSION_TOKEN, dashboard_token, or api_token found in desktop electron .cjs files
- auth.json is 5745 bytes

## Concepts
- authentication storage
- session management
- credential handling
- auth.json

## Files
- `~/.hermes/auth.json`
- `~/.hermes/mcp-tokens`
- `~/.hermes/sessions`

_Importance: 5 · Confidence: 1_
