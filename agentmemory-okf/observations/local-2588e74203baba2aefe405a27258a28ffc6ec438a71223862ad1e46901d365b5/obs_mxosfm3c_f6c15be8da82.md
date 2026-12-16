---
type: CommandRun
title: Inspect Postfix mail logs and queue
description: Investigating bounced email 37B9E5AF0F via SSH
resource: agentmemory://observation/obs_mxosfm3c_f6c15be8da82
tags: ["Postfix", "RFC 5322 compliance", "SMTP bounce", "duplicate headers", "mail queue", "commandrun"]
timestamp: 2026-12-15T14:19:33.144156+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 6
confidence: 1
---
# Summary

A command was executed via SSH to check the status of a specific mail transaction in the Postfix logs. The investigation revealed that Gmail rejected the message because it contained multiple Subject headers, violating RFC 5322 standards.

## Facts
- Message ID 37B9E5AF0F bounced when sending to admin@carltontc.com via aspmx.l.google.com
- Error: 550-5.7.1 This message is not RFC 5322 compliant. There are multiple Subject headers.
- The bounce was caused by non-compliance with RFC 5322 specifications regarding duplicate Subject headers.
- The sender is no-reply@carltontc.com

## Concepts
- Postfix
- RFC 5322 compliance
- SMTP bounce
- duplicate headers
- mail queue

## Files
- `/var/log/mail.log`

_Importance: 6 · Confidence: 1_
