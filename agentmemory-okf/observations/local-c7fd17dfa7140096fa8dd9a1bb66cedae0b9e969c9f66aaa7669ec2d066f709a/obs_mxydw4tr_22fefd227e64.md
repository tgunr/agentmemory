---
type: CommandRun
title: Himalaya email CLI version and account list check
description: Terminal command executed via cron task
resource: agentmemory://observation/obs_mxydw4tr_22fefd227e64
tags: ["Himalaya email client", "IMAP SMTP", "command line tool", "cron job", "commandrun"]
timestamp: 2026-12-22T07:30:11.439250+00:00
source: agentmemory
session_id: local-c7fd17dfa7140096fa8dd9a1bb66cedae0b9e969c9f66aaa7669ec2d066f709a
importance: 3
confidence: 1
---
# Summary

A terminal command checked the Himalaya email CLI version and listed configured accounts. Himalaya v2.1.0 is installed on macOS aarch64 with support for IMAP, SMTP, JMAP, Gmail, and multiple storage backends. Two accounts are configured: a default IMAP/SMTP account and a Gmail IMAP/SMTP account.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Build features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Two accounts configured: "default" (imap, smtp, default=yes) and "gmail" (imap, smtp)
- Command exit code: 0, no errors
- Task ID: cron:4146a8cc1cca:e3fedb5b40aa409da3a927c9b6062f7e

## Concepts
- Himalaya email client
- IMAP SMTP
- command line tool
- cron job

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
