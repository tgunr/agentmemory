---
type: CommandRun
title: Inspect auth library and admin config
description: Remote execution via SSH to analyze password reset and policy logic
resource: agentmemory://observation/obs_mxp3coc3_157eb2c18a38
tags: ["password reset flow", "password policy", "PHP authentication library", "admin credentials management", "cc_auth_send_reset_email", "commandrun"]
timestamp: 2026-12-15T19:25:11.859494+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 5
confidence: 1
---
# Summary

The command remotely inspected the authentication library and the admin configuration file. It revealed the implementation details of the password reset email flow and the password policy validation logic.

## Facts
- Function `cc_auth_send_reset_email` uses a global hook `CC_AUTH_MAIL_HOOK` for custom mail delivery.
- `cc_auth_password_policy_error` enforces minimum length `CC_AUTH_PASSWORD_MIN`, confirmation matching, and ensures the new password differs from the current one.
- `cc_auth_write_password_hash` updates the admin configuration file located outside the webroot.
- Admin configuration is stored in `/alpha/sites/cc-admin/config.php` and contains a `password_hash`.

## Concepts
- password reset flow
- password policy
- PHP authentication library
- admin credentials management
- cc_auth_send_reset_email

## Files
- `/alpha/sites/cc/auth/auth-lib.php`
- `/alpha/sites/cc-admin/config.php`

_Importance: 5 · Confidence: 1_
