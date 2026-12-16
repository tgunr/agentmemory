---
type: CommandRun
title: Inspect mailpit status and postfix logs
description: Remote execution via SSH to diagnose mail delivery issues
resource: agentmemory://observation/obs_mxosax0e_c4e2e2e34000
tags: ["postfix bounce", "Spamhaus PBL", "podman", "rate limiting/throttling", "SMTP error 550 5.7.1", "commandrun"]
timestamp: 2026-12-15T14:15:54.014476+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 6
confidence: 1
---
# Summary

The user executed a remote command to stop Mailpit, inspect throttle settings, and check mail logs. The investigation revealed that outbound emails are being rejected by iCloud because the server's IP is listed in the Spamhaus PBL (Policy Block List).

## Facts
- Stopped the podman container 'cc-mailpit' on host 10.1.2.1
- Read /alpha/sites/cc-admin/reset-throttle.json which contains IP and email throttle timestamps
- Postfix logs show email to davec@mac.com bounced with status 550 5.7.1
- Bounce reason: IP 98.96.55.218 is listed in Spamhaus PBL

## Concepts
- postfix bounce
- Spamhaus PBL
- podman
- rate limiting/throttling
- SMTP error 550 5.7.1

## Files
- `/alpha/sites/cc-admin/reset-throttle.json`
- `/var/log/mail.log`

_Importance: 6 · Confidence: 1_
