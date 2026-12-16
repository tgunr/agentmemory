---
type: file_edit
title: Update website documentation on admin and mail flows
description: Patching documentation for carltoncrafted-website
resource: agentmemory://observation/obs_mxp3hrx5_4acaab163355
tags: ["admin authentication flow", "mail delivery troubleshooting", "audit log verification", "PHP security architecture", "file_edit"]
timestamp: 2026-12-15T19:29:09.785252+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 6
confidence: 1
---
# Summary

The documentation was updated to provide critical architectural details regarding the admin area and email delivery troubleshooting. It explicitly defines the location of sensitive configuration files outside the webroot and outlines the correct debugging procedure for mail delivery issues.

## Facts
- Admin credentials and runtime data are located outside the webroot in /alpha/sites/cc-admin/
- Critical files in admin directory: config.php, audit.log, reset-tokens.json, reset-throttle.json
- The audit.log is the authoritative source for app actions (logins, resets, mail handoffs)
- Password reset flow: /admin/forgot-password.php -> /auth/forgot-password.php -> auth/mail-lib.php -> pve postfix
- Mail troubleshooting requires tracing API -> audit log -> /var/log/mail.log queue id

## Concepts
- admin authentication flow
- mail delivery troubleshooting
- audit log verification
- PHP security architecture

## Files
- `carltoncrafted-website`
- `references/mail-and-password-reset.md`

_Importance: 6 · Confidence: 1_
