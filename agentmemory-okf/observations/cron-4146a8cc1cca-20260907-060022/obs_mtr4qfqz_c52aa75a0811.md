---
type: CommandRun
title: himalaya account list shows default email account
description: Terminal command listing configured email accounts
resource: agentmemory://observation/obs_mtr4qfqz_c52aa75a0811
tags: ["email account configuration", "himalaya email client", "IMAP SMTP", "commandrun"]
timestamp: 2026-09-07T11:00:36.532557+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_060022
importance: 3
confidence: 1
---
# Summary

The user ran himalaya account list to inspect configured email accounts. The output shows a single account named "default" with IMAP and SMTP backends, set as the default account. The command completed successfully with exit code 0.

## Facts
- Command executed: himalaya account list 2&>1 | head -20
- One account configured named "default"
- Account backends: IMAP, SMTP
- Account is marked as DEFAULT: yes
- Exit code: 0, no error

## Concepts
- email account configuration
- himalaya email client
- IMAP SMTP

_Importance: 3 · Confidence: 1_
