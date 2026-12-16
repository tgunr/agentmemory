---
type: CommandRun
title: Verify mail delivery via PHP and Postfix
description: Testing custom headers and sender spoofing on remote host
resource: agentmemory://observation/obs_mxp34y61_c47eec781c25
tags: ["PHP mail function", "Postfix mail server", "Email header injection", "SMTP relay", "mail log analysis", "commandrun"]
timestamp: 2026-12-15T19:19:11.353041+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 5
confidence: 1
---
# Summary

The user executed a remote command via SSH to test if the local PHP environment and Postfix mail server correctly handle custom headers and specific 'From' addresses. The resulting logs confirm that the mail queue successfully processed the message and attempted delivery through the SMTP relay.

## Facts
- Command executed via SSH to 10.1.2.1 as root
- Used PHP's mail() function to send an email from 'no-reply@carltontc.com' to 'admin@carltontc.com'
- Injected custom 'X-Mailer: hermes-diag' and 'From: Carlton Crafted' headers
- Postfix logs confirm the mail was picked up and processed
- The mail log shows successful handoff to smtp.gmail.com for external delivery

## Concepts
- PHP mail function
- Postfix mail server
- Email header injection
- SMTP relay
- mail log analysis

## Files
- `/var/log/mail.log`

_Importance: 5 · Confidence: 1_
