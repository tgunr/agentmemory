---
type: CommandRun
title: Test Authentication API via SSH
description: Executing remote curl command to verify Docmost login endpoint
resource: agentmemory://observation/obs_mvzhz54a_b62afeb8a26f
tags: ["API authentication", "REST API", "Cookie-based session management", "SSH tunneling", "commandrun"]
timestamp: 2026-11-02T16:52:51.745616+00:00
source: agentmemory
session_id: 20261029_010915_e2b06b
importance: 5
confidence: 1
---
# Summary

The user attempted to verify the Docmost authentication flow by sending a POST request with credentials through an SSH tunnel. The API responded successfully, returning session cookies including an authToken.

## Facts
- Target endpoint: https://docmost.polymicro.net/api/auth/login
- Authentication successful with HTTP/1.1 200 OK
- Response contains 'mfaToken' and 'authToken' cookies
- Command executed remotely on pve.local via SSH

## Concepts
- API authentication
- REST API
- Cookie-based session management
- SSH tunneling

_Importance: 5 · Confidence: 1_
