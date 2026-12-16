---
type: CommandRun
title: Search README for mail and environment configuration
description: SSH command to grep configuration details in cc-admin
resource: agentmemory://observation/obs_mxorxqxq_c03796bd4c2a
tags: ["environment variables", "CSPRNG tokens", "PHP mail()", "password reset flow", "commandrun"]
timestamp: 2026-12-15T14:05:39.614544+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The user ran a remote grep command via SSH to inspect the README.md for mail-related and environment variables in the cc-admin site. The output reveals critical configuration constants like CC_PUBLIC_BASE_URL and CC_MAIL_FROM, as well as the authentication reset flow logic.

## Facts
- CC_PUBLIC_BASE_URL defines the link base URL (defaults to request host)
- CC_MAIL_FROM defines the sender email (defaults to no-reply@carltontc.com)
- CC_ADMIN_EMAIL can override the admin account address
- Email delivery uses PHP mail() via pve postfix; failures log 'MAIL SEND FAILED'
- Password reset tokens are 32 CSPRNG bytes, base64url encoded
- Email addresses are recorded as truncated hashes to prevent logging

## Concepts
- environment variables
- CSPRNG tokens
- PHP mail()
- password reset flow

## Files
- `/alpha/sites/cc-admin/README.md`

_Importance: 5 · Confidence: 1_
