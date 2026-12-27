---
type: CommandRun
title: Abacus AI API key validation and keychain scan
description: Tested Bearer and X-Abacus-ApiKey auth headers against listProjects; both returned 403
resource: agentmemory://observation/obs_mthh0at7_efcc3b138b5a
tags: ["API authentication", "Abacus AI API", "macOS keychain", "Bearer token", "X-Abacus-ApiKey", "commandrun"]
timestamp: 2026-08-31T16:46:30.328248+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

Attempted to authenticate to the Abacus AI API using two different header schemes (Authorization: Bearer and X-Abacus-ApiKey) against the listProjects endpoint; both were rejected with 403, indicating the provided key is invalid or lacks permission. A subsequent keychain dump revealed an existing stored credential under "AbacusAI Safe Storage" / "AbacusAI Key" that may be the correct key to use instead.

## Facts
- Bearer token auth on https://api.abacus.ai/api/v1/listProjects returned HTTP 403 with {"success": false, "error": "Invalid API Key", "errorType": "GenericPermissionDeniedError"}
- X-Abacus-ApiKey header auth on same endpoint returned HTTP 403 with body "403 Forbidden"
- macOS keychain scan found a generic password entry: service "AbacusAI Safe Storage", account "AbacusAI Key"
- The KEY shell variable was masked as *** in the command input; actual value not recorded

## Concepts
- API authentication
- Abacus AI API
- macOS keychain
- Bearer token
- X-Abacus-ApiKey

## Files
- `/tmp/b1.json`
- `/tmp/b2.json`

_Importance: 5 · Confidence: 1_
