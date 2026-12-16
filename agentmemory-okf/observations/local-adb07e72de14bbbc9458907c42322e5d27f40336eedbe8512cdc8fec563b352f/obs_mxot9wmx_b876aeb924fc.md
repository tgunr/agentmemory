---
type: CommandRun
title: Search password reset documentation
description: Grep README.md for authentication-related endpoints
resource: agentmemory://observation/obs_mxot9wmx_b876aeb924fc
tags: ["authentication endpoints", "password reset flow", "user enumeration prevention", "rate limiting", "audit logging", "commandrun"]
timestamp: 2026-12-15T14:43:06.489809+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 5
confidence: 1
---
# Summary

The user searched the project README via SSH to identify authentication and password reset workflows. This revealed critical details about API endpoints, security measures against enumeration, and rate-limiting configurations.

## Facts
- Endpoint `POST /auth/forgot-password` returns 200 even if email doesn't exist to prevent enumeration.
- Endpoint `POST /auth/reset-password` handles token-based password updates.
- Rate limits are defined in `reset-throttle.json`: 5/IP and 3/email for forgot-password; 10/IP for reset-password.
- Audit logs for auth events are stored in `audit.log`.
- Default reset page path is defined by `CC_RESET_PAGE_PATH` (default `/admin/reset-password.php`).

## Concepts
- authentication endpoints
- password reset flow
- user enumeration prevention
- rate limiting
- audit logging

## Files
- `/alpha/sites/cc-admin/README.md`

_Importance: 5 · Confidence: 1_
