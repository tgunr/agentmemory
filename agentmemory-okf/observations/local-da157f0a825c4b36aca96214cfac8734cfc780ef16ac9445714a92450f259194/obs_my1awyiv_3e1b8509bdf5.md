---
type: CommandRun
title: himalaya CLI email list retrieved successfully
description: Ran himalaya --version and envelope list on macOS via Homebrew
resource: agentmemory://observation/obs_my1awyiv_3e1b8509bdf5
tags: ["himalaya CLI email client", "IMAP/SMTP email", "Homebrew macOS", "correo electrónico", "commandrun"]
timestamp: 2026-12-24T08:30:09.607619+00:00
source: agentmemory
session_id: local-da157f0a825c4b36aca96214cfac8734cfc780ef16ac9445714a92450f259194
importance: 4
confidence: 1
---
# Summary

Executed a terminal command to check the himalaya email client version and list recent emails from the default account. Himalaya v2.1.0 is built for macOS aarch64 with broad protocol support including IMAP, SMTP, JMAP, and Gmail. The command returned successfully, displaying 25 recent messages with subjects, senders, dates, and sizes.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macos aarch64
- Features enabled: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: himalaya envelope list --account default --page-size 25 | tail -40
- Exit status: ok, duration 1722ms, no error
- Task ID: cron:4146a8cc1cca:3a90e3cd6e5f45588a591cd962f9c9c7
- Email list shows 25 messages dated 2026-12-23 to 2026-12-24 from senders including root, Affinity, cron jobs, ACME DOLL, Beamer, Robinhood, USAA, Cornell Lab
- Message sizes range from 8.41 KiB to 106.66 KiB

## Concepts
- himalaya CLI email client
- IMAP/SMTP email
- Homebrew macOS
- correo electrónico

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
