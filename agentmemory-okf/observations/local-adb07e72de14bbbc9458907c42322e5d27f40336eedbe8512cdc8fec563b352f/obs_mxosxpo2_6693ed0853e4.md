---
type: CommandRun
title: Inspect auth-lib.php constants and functions
description: Grep for function and const definitions via SSH
resource: agentmemory://observation/obs_mxosxpo2_6693ed0853e4
tags: ["PHP authentication", "rate limiting", "token management", "security constants", "commandrun"]
timestamp: 2026-12-15T14:33:37.586789+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 5
confidence: 1
---
# Summary

Ran a remote grep command to map out the constants and function signatures in the authentication library. This provides a functional overview of the security policies, token management, and rate-limiting logic used by the application.

## Facts
- Token TTL is set between 1800 and 3600 seconds
- Password minimum length is 12 characters
- Rate limiting: 5 requests/IP/15min for forgot-password; 3 requests/email/15min; 10 resets/IP/15min
- Token hashing uses sha256
- Reset tokens are stored in /alpha/sites/cc/auth/reset-tokens.json
- Throttle data is stored in /alpha/sites/cc/auth/reset-throttle.json

## Concepts
- PHP authentication
- rate limiting
- token management
- security constants

## Files
- `/alpha/sites/cc/auth/auth-lib.php`

_Importance: 5 · Confidence: 1_
