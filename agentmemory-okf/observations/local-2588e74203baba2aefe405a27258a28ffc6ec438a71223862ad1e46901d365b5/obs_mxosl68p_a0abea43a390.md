---
type: file_edit
title: Update README documentation for email reset mechanism
description: Refining technical details of the authentication email flow
resource: agentmemory://observation/obs_mxosl68p_a0abea43a390
tags: ["Host header poisoning prevention", "SMTP configuration", "PHP mail()", "Template rendering", "Audit logging", "file_edit"]
timestamp: 2026-12-15T14:23:52.537454+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 3
confidence: 1
---
# Summary

The README was updated to provide more accurate and detailed documentation regarding the email password reset process. It now explicitly mentions the template location, the security measure against Host header poisoning, and the configuration options for SMTP delivery.

## Facts
- `cc_auth_send_reset_email()` in `auth-lib.php` uses templates from `auth/mail-lib.php`
- Link base uses `CC_PUBLIC_BASE_URL` (set via `.htaccess` SetEnv) to prevent Host header poisoning
- SMTP delivery is supported via `CC_SMTP_*` environment variables (`HOST`, `PORT`, `SECURE`, `USER`, `PASS`)
- Fallback delivery uses PHP `mail()`/pve postfix
- Failure logging includes reason and hashed recipient in `audit.log` and PHP error log

## Concepts
- Host header poisoning prevention
- SMTP configuration
- PHP mail()
- Template rendering
- Audit logging

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_3060a0ca/README.md`
- `auth-lib.php`
- `auth/mail-lib.php`

_Importance: 3 · Confidence: 1_
