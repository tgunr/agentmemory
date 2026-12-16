---
type: CommandRun
title: Verify Password Reset Email Delivery
description: Testing forgot-password functionality via SSH and mail log inspection
resource: agentmemory://observation/obs_mxosbbba_1869c3901818
tags: ["RFC 5322 compliance", "Postfix mail logs", "SMTP bounce error", "email header violation", "Postfix qmgr", "commandrun"]
timestamp: 2026-12-15T14:16:12.550459+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 6
confidence: 1
---
# Summary

The user attempted to trigger a password reset and verify the resulting email via server logs. The email delivery failed because the outgoing mail violates RFC 5322 standards (duplicate headers) and lacks proper authorization to relay directly to Google's servers.

## Facts
- Triggered a password reset for admin@carltontc.com via curl POST to /auth/forgot-password.
- Postfix logs show the email attempt was bounced by Google (aspmx.l.google.com).
- Bounce Reason 1: RFC 5322 non-compliance (Multiple To headers).
- Bounce Reason 2: NotAuthorizedError (IP not authorized to send directly to Gmail).

## Concepts
- RFC 5322 compliance
- Postfix mail logs
- SMTP bounce error
- email header violation
- Postfix qmgr

## Files
- `/var/log/mail.log`

_Importance: 6 · Confidence: 1_
