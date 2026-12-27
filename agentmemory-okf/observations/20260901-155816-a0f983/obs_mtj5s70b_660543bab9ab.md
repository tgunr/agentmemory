---
type: FileRead
title: Inspect post_remember auth and retry logic in okf_to_agentmemory.py
description: ~/.hermes/scripts/okf_to_agentmemory.py lines 128-160
resource: agentmemory://observation/obs_mtj5s70b_660543bab9ab
tags: ["HTTP retry with backoff", "Bearer token authentication", "AgentMemory remember endpoint", "fileread"]
timestamp: 2026-09-01T21:07:48.726671+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 3
confidence: 1
---
# Summary

The inspected segment defines the HTTP client used to push OKF memories into AgentMemory, including Bearer-token auth and retry/backoff for transient 404/5xx responses. No secrets were exposed by the command.

## Facts
- post_remember(url, secret, payload, retries=3) POSTs to {url}/agentmemory/remember with JSON body
- Authentication uses "Authorization: Bearer {secret}" header plus Content-Type application/json
- Retries up to 3 attempts with backoff sleep 2.0*(attempt+1) seconds
- Returns (status, body) on success (200/201) or last status/body after exhausting retries
- Handles HTTPError and generic exceptions, truncating error body to 200 chars

## Concepts
- HTTP retry with backoff
- Bearer token authentication
- AgentMemory remember endpoint

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 3 · Confidence: 1_
