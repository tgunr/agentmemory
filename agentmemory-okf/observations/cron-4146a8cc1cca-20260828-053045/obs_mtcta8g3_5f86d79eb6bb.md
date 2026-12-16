---
type: CommandRun
title: Check himalaya version and accounts
description: Verifying email client configuration
resource: agentmemory://observation/obs_mtcta8g3_5f86d79eb6bb
tags: ["himalaya email client", "SMTP backend", "email configuration", "commandrun"]
timestamp: 2026-08-28T10:31:18.336466+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_053045
importance: 2
confidence: 1
---
# Summary

The user executed commands to inspect the installation and account configuration of the himalaya email client. The output confirms a functional SMTP backend setup with a single default account.

## Facts
- himalaya version is v1.1.0
- Build: macos aarch64
- Features enabled: smtp, wizard, pgp-commands, imap, maildir, sendmail
- One account configured: 'default' using SMTP backend (set as default)

## Concepts
- himalaya email client
- SMTP backend
- email configuration

_Importance: 2 · Confidence: 1_
