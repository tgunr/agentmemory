---
type: CommandRun
title: Himalaya CLI version and account list checked
description: Cron task executed terminal command to inspect Himalaya installation
resource: agentmemory://observation/obs_mxyzbqra_a92202b1a0e6
tags: ["Himalaya email client CLI", "IMAP SMTP account configuration", "macOS aarch64 build", "commandrun"]
timestamp: 2026-12-22T17:30:11.638625+00:00
source: agentmemory
session_id: local-522d374b5d395986c1ca91508cca8125cbc5129a3eaf66a6ec74c333235566d0
importance: 3
confidence: 1
---
# Summary

A cron task ran a terminal command to check the Himalaya version and list configured email accounts. Himalaya v2.1.0 is installed on macOS aarch64 with broad backend support including IMAP, SMTP, JMAP, and Gmail. Two accounts exist, with "default" marked as the default account using IMAP and SMTP backends.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with backends: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64
- Two accounts configured: "default" (imap, smtp, default=yes) and "gmail" (imap, smtp)
- Command exit code: 0, no error, duration 902ms

## Concepts
- Himalaya email client CLI
- IMAP SMTP account configuration
- macOS aarch64 build

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
