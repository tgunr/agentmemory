---
type: CommandRun
title: Probing authentication endpoints
description: Testing password reset and forgotten password flows via curl
resource: agentmemory://observation/obs_mxouqard_a533408afe5a
tags: ["authentication flow", "password reset", "endpoint discovery", "HTTP 405 Method Not Allowed", "commandrun"]
timestamp: 2026-12-15T15:23:50.905991+00:00
source: agentmemory
session_id: local-817e64e68086bdeb78a0a4f19fe1c1a506f45e21f108e61360c2a2eaa0362a53
importance: 5
confidence: 1
---
# Summary

The agent performed a series of curl commands to map the password recovery surface area. It identified the functional POST endpoint for password resets and discovered an alternative PHP-based form at /admin/forgot-password.php.

## Facts
- GET /auth/forgot-password returns 405 Method Not Allowed
- POST /auth/forgot-password returns 200 OK with JSON message: {"ok":true,"message":"If an account exists for that address, we sent a reset link."}
- GET /reset-password/ returns 200 OK
- GET /admin/forgot-password.php returns 200 OK

## Concepts
- authentication flow
- password reset
- endpoint discovery
- HTTP 405 Method Not Allowed

_Importance: 5 · Confidence: 1_
