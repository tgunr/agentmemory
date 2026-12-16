---
type: CommandRun
title: Inspect authentication and config files via SSH
description: Remote inspection of PHP auth logic and admin credentials
resource: agentmemory://observation/obs_mxorn8ge_22ef4f4ab037
tags: ["PHP authentication", "bcrypt hashing", "rate limiting", "PII privacy (email hashing)", "environment variables", "commandrun"]
timestamp: 2026-12-15T13:57:29.102103+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 6
confidence: 1
---
# Summary

Executed a remote command via SSH to audit the authentication flow and configuration. Discovered the password reset mechanism, admin credential storage format, and specific rate-limiting and email-handling logic in the core auth library.

## Facts
- reset-password.php handles POST requests with token and new password
- config.php contains a bcrypt hash for the admin account, located outside webroot
- auth-lib.php implements rate limiting (CC_AUTH_RATE_EMAIL_MAX = 3) and email lookup
- The system uses CC_PUBLIC_BASE_URL environment variable for base URLs
- Emails are stored as SHA256 hashes (first 12 chars) for privacy

## Concepts
- PHP authentication
- bcrypt hashing
- rate limiting
- PII privacy (email hashing)
- environment variables

## Files
- `/alpha/sites/cc/auth/reset-password.php`
- `/alpha/sites/cc-admin/config.php`
- `/alpha/sites/cc/auth/auth-lib.php`

_Importance: 6 · Confidence: 1_
