---
type: discovery
title: Invalid/old/stored kilo.ai keys all yield identical 401; pasted key matches no stored variant
description: Debugging kilo.ai gateway auth against /tmp/aps.json stored secrets
resource: agentmemory://observation/obs_muct5rj8_52ef034ccde9
tags: ["kilo.ai gateway authentication", "INVALID_TOKEN 401", "API key mismatch debugging", "discovery"]
timestamp: 2026-09-22T15:07:32.129316+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

The pasted 311-char key does not equal the stored 312-byte secret under any tested whitespace/quoting variant, and invalid/old keys produce an identical 401, so the gateway cannot distinguish key classes client-side. The pasted credential is likely truncated or altered relative to the stored secret.

## Facts
- Invalid token returns HTTP 401 with body {"error":{"code":"INVALID_TOKEN","message":"Your authentication token is invalid. Please sign in again."},"error_type":"authentication_required"}
- Old 268-char stored secret (empty-id slot, sha12=48d7e38cf735) returns the same 401 INVALID_TOKEN shape
- Stored 312-byte secret (key id 42e763a7-3c77-4992-88ae-7b59b351ed73, sha12=acbc0aba30a3) is the comparison target
- Pasted key is 311 chars (sha12=2bc4045942a8); none of plain/nl/quoted/crlf variants match the stored 312-byte secret hash
- Adding a newline makes length 312 but hash (4619a8972cd4) still differs from stored (acbc0aba30a3), so mismatch is not just trailing whitespace

## Concepts
- kilo.ai gateway authentication
- INVALID_TOKEN 401
- API key mismatch debugging

## Files
- `/tmp/aps.json`
- `/tmp/kilo.key`

_Importance: 5 · Confidence: 1_
