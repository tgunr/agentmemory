---
type: discovery
title: Inspected Hermes CLI authentication tokens
description: Ran Python code to read and summarize /Users/davec/.hermes/shared/nous_auth.json
resource: agentmemory://observation/obs_mt4ha85b_aca6fd6881bf
tags: ["OAuth2 authentication", "JWT access token", "refresh token", "Hermes CLI auth", "credential storage", "discovery"]
timestamp: 2026-08-22T14:33:13.147958+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

Executed a Python snippet to dump the Hermes CLI auth JSON file, revealing stored OAuth2 credentials including a long-lived JWT access token, a refresh token, client identifier, Bearer type, inference scope, and service base URLs, all timestamped 2026-08-22. This confirms local authentication state exists for the Hermes CLI/inference tooling.

## Facts
- Read JSON auth file at /Users/davec/.hermes/shared/nous_auth.json via execute_code
- File contains schema version 1, client_id "hermes-cli", token_type "Bearer"
- access_token length 1778 chars (JWT-format, starts with eyJhbGciOiJS)
- refresh_token length 67 chars (starts with rt_vprYlSshB)
- scope length 16 chars, begins with "inference:in"
- expires_at, obtained_at, and updated_at all dated 2026-08-22
- inference_base_url length 41, portal_base_url length 31
- Command completed successfully: exit_code 0, duration 0.07s

## Concepts
- OAuth2 authentication
- JWT access token
- refresh token
- Hermes CLI auth
- credential storage

## Files
- `/Users/davec/.hermes/shared/nous_auth.json`

_Importance: 5 · Confidence: 1_
