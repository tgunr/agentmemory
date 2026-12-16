---
type: task
title: Password reset flow verification and bug fix
description: Completed E2E testing and resolved opcache-related authentication bug
resource: agentmemory://observation/obs_mxoupjkb_b587d4cf1c30
tags: ["E2E testing", "opcache invalidation", "sandboxed php server", "mail shim", "environment isolation", "task"]
timestamp: 2026-12-15T15:23:15.659124+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 8
confidence: 1
---
# Summary

The password reset flow was verified through end-to-end testing and manual walkthrough. A critical bug involving opcache delaying password invalidation was identified and fixed, and test isolation was improved via a data directory override.

## Facts
- Fixed bug where opcache.revalidate_freq=60 caused old admin password to remain valid for up to 60s after reset.
- Implemented opcache_invalidate() in cc_auth_write_password_hash() to ensure immediate password updates.
- Added CC_ADMIN_DATA_DIR override to prevent tests from overwriting live audit logs and login counters.
- Created auth.e2e.test.php which runs the site via sandboxed php -S with a fake sendmail shim.
- Set PHP_CLI_SERVER_WORKERS=4 to prevent server deadlocks during self-calling API requests.
- All tests passed: auth.e2e.test.php (32/32), auth.test.php (23/23), and mail.test.php (54/54).

## Concepts
- E2E testing
- opcache invalidation
- sandboxed php server
- mail shim
- environment isolation

## Files
- `/alpha/sites/cc/auth/auth.e2e.test.php`
- `/alpha/sites/cc/auth/auth-lib.php`
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc-admin/README.md`

_Importance: 8 · Confidence: 1_
