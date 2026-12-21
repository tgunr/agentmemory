---
type: CommandRun
title: List configured himalaya email accounts
description: Terminal command himalaya account list returned one default account
resource: agentmemory://observation/obs_mts580nu_acddac17da01
tags: ["email CLI configuration", "himalaya", "IMAP SMTP", "commandrun"]
timestamp: 2026-09-08T04:02:02.964900+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_230052
importance: 3
confidence: 1
---
# Summary

The terminal ran himalaya account list and returned a single configured email account named default using IMAP and SMTP backends. The account is marked as the default. This confirms basic email account setup in the himalaya CLI.

## Facts
- Command executed: himalaya account list
- Exit code: 0
- One account configured: name default
- Backends: IMAP, SMTP
- Default account: yes

## Concepts
- email CLI configuration
- himalaya
- IMAP SMTP

_Importance: 3 · Confidence: 1_
