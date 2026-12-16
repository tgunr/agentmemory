---
type: FileRead
title: Read password reset endpoint
description: /auth/reset-password.php
resource: agentmemory://observation/obs_mxottrr7_3a129d9a91bf
tags: ["PHP authentication", "password reset flow", "RESTful API design", "security headers", "fileread"]
timestamp: 2026-12-15T14:58:33.283305+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 4
confidence: 1
---
# Summary

The user read the source code for the password reset handler to understand its input requirements and dependency on auth-lib.php. This file manages the orchestration between HTTP requests and the internal authentication library.

## Facts
- Endpoint handles POST requests for password resets using a token and new password.
- Requires auth-lib.php for core logic functions: cc_auth_read_input, cc_auth_reset_password, and cc_auth_input_field.
- Supports multiple field name aliases for password and confirmation (e.g., 'new_password', 'confirm').
- Sets security headers: X-Content-Type-Options: nosniff and Referrer-Policy: no-referrer.

## Concepts
- PHP authentication
- password reset flow
- RESTful API design
- security headers

## Files
- `/Volumes/alpha/sites/cc/auth/reset-password.php`

_Importance: 4 · Confidence: 1_
