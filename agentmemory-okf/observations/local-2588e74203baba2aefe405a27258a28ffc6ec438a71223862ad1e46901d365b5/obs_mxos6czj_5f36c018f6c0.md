---
type: CommandRun
title: Run authentication test suite via SSH
description: Executing auth.test.php on remote server
resource: agentmemory://observation/obs_mxos6czj_5f36c018f6c0
tags: ["PHP unit testing", "rate limiting", "token expiration", "per-IP throttling", "per-email throttling", "SSH remote execution", "commandrun"]
timestamp: 2026-12-15T14:12:21.439237+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The user executed a remote PHP test script via SSH to validate the authentication module's security features. All 23 security tests, specifically focusing on rate limiting and token expiration, passed successfully.

## Facts
- Command executed: ssh root@10.1.2.1 'cd /alpha/sites/cc/auth && runuser -u www-data -- php auth.test.php 2&>&1 | tail -6'
- Tests verified: expired token handling, per-IP throttling, and per-email throttling logic
- Test results: 23 passed, 0 failed

## Concepts
- PHP unit testing
- rate limiting
- token expiration
- per-IP throttling
- per-email throttling
- SSH remote execution

## Files
- `/alpha/sites/cc/auth/auth.test.php`

_Importance: 5 · Confidence: 1_
