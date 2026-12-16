---
type: CommandRun
title: Verify password reset token logging
description: Testing if sensitive tokens appear in Apache access logs via SSH
resource: agentmemory://observation/obs_mxos5g7k_c29054d43ab2
tags: ["sensitive data exposure", "log sanitization", "Apache access logs", "GET parameter security", "commandrun"]
timestamp: 2026-12-15T14:11:38.960843+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 6
confidence: 1
---
# Summary

The user performed a security test to see if password reset tokens are being leaked into the Apache access logs. The test confirmed that the token sent via the GET parameter was not logged, although the request itself was processed.

## Facts
- Executed a command via SSH to root@10.1.2.1
- Generated a random 32-byte hex token to simulate a password reset request
- Attempted to trigger a GET request to /reset-password/?token=[TOKEN] with Host: carltontc.com
- The grep for the token in /var/log/apache2/carltoncrafted-access.log returned 0 matches
- Recent logs show access to /admin/reset-password-lib.php (403) and /admin/reset-password.js (200)

## Concepts
- sensitive data exposure
- log sanitization
- Apache access logs
- GET parameter security

## Files
- `/var/log/apache2/carltoncrafted-access.log`

_Importance: 6 · Confidence: 1_
