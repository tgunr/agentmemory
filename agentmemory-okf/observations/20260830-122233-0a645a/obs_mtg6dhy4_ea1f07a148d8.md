---
type: CommandRun
title: Probed chat API endpoints on pve.local via SSH
description: SSH to pve.local, extracted Bearer token, tested five endpoints on localhost:9119
resource: agentmemory://observation/obs_mtg6dhy4_ea1f07a148d8
tags: ["API endpoint probing", "Bearer token authentication", "HTTP status codes 401 302", "curl API testing", "Hermes service", "commandrun"]
timestamp: 2026-08-30T19:01:04.150758+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command was run against pve.local to extract a Bearer token from ~/.hermes/.env and probe common chat/completion API endpoints on localhost port 9119. Three endpoints rejected the request with 401, while two returned 302 redirects, suggesting authentication or endpoint discovery is still in progress for the Hermes service.

## Facts
- Connected to pve.local via SSH and extracted a Bearer token (pattern: cfat_[A-Za-z0-9]+) from ~/.hermes/.env; token length is 53 characters
- Tested five POST endpoints on http://127.0.0.1:9119: /api/chat, /chat, /api/v1/chat/completions, /api/message, /send
- /api/chat, /api/v1/chat/completions, and /api/message returned HTTP 401 (unauthorized)
- /chat and /send returned HTTP 302 (redirect)
- curl used --max-time 15 with Authorization and Content-Type headers; command exit code was 0

## Concepts
- API endpoint probing
- Bearer token authentication
- HTTP status codes 401 302
- curl API testing
- Hermes service

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
