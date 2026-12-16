---
type: CommandRun
title: Verify PHP syntax, test suite, and security guards via SSH
description: Remote execution of linting, unit tests, and permission checks
resource: agentmemory://observation/obs_mxosmtue_0fabd10bce14
tags: ["PHP linting", "unit testing", "filesystem permissions", "HTTP 403 Forbidden", "security hardening", "commandrun"]
timestamp: 2026-12-15T14:25:09.782714+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

Ran a comprehensive verification suite over SSH on the remote production/staging environment. The tests confirmed that all PHP scripts are syntactically correct, functional tests pass, and security headers/htaccess rules are correctly blocking direct access to library files.

## Facts
- PHP linting passed for auth-lib.php, mail-lib.php, mail.test.php, forgot-password.php, and reset-password.php.
- Auth tests: 23 passed, 0 failed.
- Mail tests: 54 passed, 0 failed.
- Files are owned by www-data:www-data with 644 permissions.
- HTTP guards are active: all sensitive PHP files return 403 Forbidden via curl check.

## Concepts
- PHP linting
- unit testing
- filesystem permissions
- HTTP 403 Forbidden
- security hardening

## Files
- `/alpha/sites/cc/auth/auth-lib.php`
- `/alpha/sites/cc/auth/mail-lib.php`
- `/alpha/sites/cc/auth/mail.test.php`
- `/alpha/sites/cc/auth/forgot-password.php`
- `/alpha/sites/cc/auth/reset-password.php`
- `/alpha/sites/cc/auth/.htaccess`

_Importance: 5 · Confidence: 1_
