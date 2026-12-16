---
type: CommandRun
title: Run authentication security tests via SSH
description: Executing PHP security test suite on remote server
resource: agentmemory://observation/obs_mxoras67_b44461f90abc
tags: ["security testing", "rate limiting", "token invalidation", "PHP security", "per-email throttle", "commandrun"]
timestamp: 2026-12-15T13:47:48.127259+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 6
confidence: 1
---
# Summary

The user ran a remote test script via SSH to verify the security properties of the authentication logic. While most security controls (token hashing, expiration, IP throttling) passed, the per-email throttling mechanism failed its specific test case.

## Facts
- Command executed: ssh -o BatchMode=yes root@10.1.2.1 ...
- The test suite validates password reset tokens, hashing, and throttling.
- 21 tests passed, 1 test failed.
- Failure: 'per-email throttle is independent of the IP' failed (implies expected dependency or incorrect isolation logic).
- File /alpha/sites/cc/admin/admin-lib.php passed syntax check.

## Concepts
- security testing
- rate limiting
- token invalidation
- PHP security
- per-email throttle

## Files
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc/auth/auth.test.php`

_Importance: 6 · Confidence: 1_
