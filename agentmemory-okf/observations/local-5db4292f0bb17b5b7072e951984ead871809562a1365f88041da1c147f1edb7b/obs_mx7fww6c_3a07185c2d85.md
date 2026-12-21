---
type: CommandRun
title: himalaya default account auth check fails (IMAP & SMTP)
description: Cron task ran himalaya account check; both protocols rejected credentials
resource: agentmemory://observation/obs_mx7fww6c_3a07185c2d85
tags: ["himalaya email client", "IMAP AUTHENTICATE PLAIN", "SMTP AUTH PLAIN", "credential authentication failure", "cron task", "commandrun"]
timestamp: 2026-12-03T10:56:59.364224+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 6
confidence: 1
---
# Summary

The cron-invoked himalaya account check reported authentication failures for the default account on both IMAP and SMTP, citing invalid credentials and a 535 5.7.8 rejection. Because the command was piped to head, the exit code does not reflect the failure, so any monitoring relying on exit status would miss the broken mail configuration.

## Facts
- Command: himalaya -a default account check 2>&1 | head -10
- Account default: imap FAIL — IMAP AUTHENTICATE PLAIN failed: NO Invalid credentials (Failure)
- smtp FAIL — SMTP AUTH PLAIN failed: rejected 535 5.7.8 Username and Password not accepted
- Pipeline exit_code 0 despite both protocol failures; duration 695ms
- Run under cron task id cron:4146a8cc1cca

## Concepts
- himalaya email client
- IMAP AUTHENTICATE PLAIN
- SMTP AUTH PLAIN
- credential authentication failure
- cron task

_Importance: 6 · Confidence: 1_
