---
type: file_write
title: Created Mail & Password Reset Troubleshooting Guide
description: Documentation for debugging end-to-end email delivery and auth flows
resource: agentmemory://observation/obs_mxp3hh16_ae18f40e1563
tags: ["email delivery troubleshooting", "SMTP relay", "MTA (Mail Transfer Agent)", "authentication flow", "password reset logic", "rate limiting", "file_write"]
timestamp: 2026-12-15T19:28:55.674868+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 5
confidence: 1
---
# Summary

Created a comprehensive technical reference for troubleshooting password reset email failures. The guide maps the entire execution path from the PHP frontend through the auth logic to the Postfix MTA and recipient mailbox behavior.

## Facts
- Request form location: /alpha/sites/cc/admin/forgot-password.php
- Reset API locations: /alpha/sites/cc/auth/forgot-password.php and reset-password.php
- Auth logic resides in auth/auth-lib.php (handles throttling, tokens, hooks)
- Mail transport uses auth/mail-lib.php (cc_mail_send)
- Runtime data in /alpha/sites/cc-admin/ includes audit.log and reset-tokens.json
- Throttling limits: 5/IP and 3/email per 15 minutes
- Audit log provides visibility into whether the app handed mail to the MTA
- Postfix relay through authenticated smarthost is required for Gmail delivery

## Concepts
- email delivery troubleshooting
- SMTP relay
- MTA (Mail Transfer Agent)
- authentication flow
- password reset logic
- rate limiting

## Files
- `references/mail-and-password-reset.md`

_Importance: 5 · Confidence: 1_
