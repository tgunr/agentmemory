---
type: FileRead
title: Read admin password reset documentation
description: Inspecting README.md via SSH for authentication flow details
resource: agentmemory://observation/obs_mxorxx2y_f39ae104d4dd
tags: ["password reset flow", "CSPRNG token", "enumeration prevention", "SHA-256 hashing", "rate limiting", "session revocation", "fileread"]
timestamp: 2026-12-15T14:05:47.578704+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The user read a portion of the README.md file on a remote server via SSH to understand the technical implementation of the administrator password reset flow. This provides critical details on token management, security measures against enumeration, and configuration variables.

## Facts
- Forgot password endpoint: POST /auth/forgot-password (returns 200 regardless of email existence to prevent enumeration)
- Reset password endpoint: POST /auth/reset-password (requires 32-byte CSPRNG token)
- Tokens are stored as SHA-256 hashes in /alpha/sites/cc-admin/reset-tokens.json
- Token TTL is 30-60 minutes, controlled by CC_RESET_TOKEN_TTL
- Redeeming a token invalidates all other outstanding tokens for that user
- Rate limiting is managed via reset-throttle.json (5/IP and 3/email for forgot-password)
- Successful reset revokes all existing admin sessions via cc_admin_revoke_sessions()
- Audit logs are stored in audit.log; email addresses are recorded as truncated hashes

## Concepts
- password reset flow
- CSPRNG token
- enumeration prevention
- SHA-256 hashing
- rate limiting
- session revocation

## Files
- `/alpha/sites/cc-admin/README.md`
- `/alpha/sites/cc/auth/auth-lib.php`
- `/alpha/sites/cc-admin/reset-tokens.json`

_Importance: 5 · Confidence: 1_
