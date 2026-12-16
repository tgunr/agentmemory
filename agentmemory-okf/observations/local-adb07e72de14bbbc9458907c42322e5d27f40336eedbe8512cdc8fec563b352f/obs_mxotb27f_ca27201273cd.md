---
type: CommandRun
title: Read README.md via SSH
description: Extracting authentication and mail configuration details
resource: agentmemory://observation/obs_mxotb27f_ca27201273cd
tags: ["password reset flow", "SMTP configuration", "environment variables", "audit logging", "security sandboxing", "commandrun"]
timestamp: 2026-12-15T14:44:00.363254+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 5
confidence: 1
---
# Summary

The user executed a remote command via SSH to inspect specific lines of the site's README. This revealed critical information regarding the authentication flow, email reset mechanisms, and environment variable configuration for the Carlton TC admin system.

## Facts
- Email reset logic is handled by `cc_auth_send_reset_email()` in `auth-lib.php` using templates in `auth/mail-lib.php`.
- Reset links use `CC_PUBLIC_BASE_URL` (set via .htaccess) and `CC_RESET_PAGE_PATH` (default `/admin/reset-password.php`).
- SMTP configuration is environment-based via `CC_SMTP_*` variables; otherwise defaults to PHP `mail()` or postfix.
- Audit logs for mail failures are recorded in `audit.log` and the PHP error log.
- The single admin account username is `admin` as defined in `config.php`.
- Sensitive data (tokens/throttle/audit) is stored in `/alpha/sites/cc-admin/`, which is outside the webroot.

## Concepts
- password reset flow
- SMTP configuration
- environment variables
- audit logging
- security sandboxing

## Files
- `/alpha/sites/cc-admin/README.md`
- `auth-lib.php`
- `auth/mail-lib.php`
- `config.php`

_Importance: 5 · Confidence: 1_
