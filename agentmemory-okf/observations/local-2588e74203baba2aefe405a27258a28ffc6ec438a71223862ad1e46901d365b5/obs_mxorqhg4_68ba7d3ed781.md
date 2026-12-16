---
type: FileRead
title: Read auth-lib.php via SSH
description: Inspecting password reset library configuration and security model
resource: agentmemory://observation/obs_mxorqhg4_68ba7d3ed781
tags: ["CSPRNG tokens", "SHA-256 hashing", "rate limiting", "account enumeration prevention", "PHP security", "fileread"]
timestamp: 2026-12-15T14:00:00.724878+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The user executed a remote SSH command to read specific line ranges of the authentication library. This was done to understand the security implementation, rate limiting constants, and admin account resolution logic.

## Facts
- File location: /alpha/sites/cc/auth/auth-lib.php
- Security model uses 32-byte CSPRNG tokens (base64url) with SHA-256 hashing for persistence.
- Token TTL is configurable via CC_RESET_TOKEN_TTL, defaulting to 30-60 minutes.
- Implements rate limiting by IP and email to prevent enumeration and brute force.
- Requires /admin/admin-lib.php for configuration paths and session revocation.
- The admin account configuration can be overridden by CC_ADMIN_EMAIL environment variable.

## Concepts
- CSPRNG tokens
- SHA-256 hashing
- rate limiting
- account enumeration prevention
- PHP security

## Files
- `/alpha/sites/cc/auth/auth-lib.php`

_Importance: 5 · Confidence: 1_
