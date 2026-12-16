---
type: FileRead
title: Read README.md for Mail and Auth configuration
description: Extracting documentation for CC_MAIL and auth testing
resource: agentmemory://observation/obs_mxoslczr_eb75a46d7f82
tags: ["SMTP configuration", "environment variable injection", "authentication testing", "audit logging", "sandboxed testing", "fileread"]
timestamp: 2026-12-15T14:24:01.287677+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 3
confidence: 1
---
# Summary

The user inspected a specific section of the README.md to understand the email delivery mechanism and the authentication testing suite. This reveals the environment variable requirements for SMTP and the directory structure for sensitive configuration data.

## Facts
- Sender defaults to `no-reply@carltontc.com` via `CC_MAIL_FROM`
- Admin email is `admin@carltontc.com` (overrideable via `CC_ADMIN_EMAIL` or config)
- SMTP configuration uses `CC_SMTP_*` environment variables
- Failures are logged as `MAIL SEND FAILED` in `audit.log`
- Token/throttle/audit data is stored in `/alpha/sites/cc-admin/` (outside webroot)
- Auth tests are run via `php /alpha/sites/cc/auth/auth.test.php` as `www-data`

## Concepts
- SMTP configuration
- environment variable injection
- authentication testing
- audit logging
- sandboxed testing

## Files
- `$HERMES_KANBAN_WORKSPACE/README.md`
- `/alpha/sites/cc/auth/auth.test.php`

_Importance: 3 · Confidence: 1_
