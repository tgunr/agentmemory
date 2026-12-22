---
type: CommandRun
title: Himalaya email CLI version and envelope list
description: Ran /opt/homebrew/bin/himalaya --version and envelope list --account default --page-size 15
resource: agentmemory://observation/obs_mxwpvotv_d83bdb761107
tags: ["Himalaya email CLI", "IMAP/JMAP email client", "envelope list", "commandrun"]
timestamp: 2026-12-21T03:30:13.747664+00:00
source: agentmemory
session_id: local-78e5e04e6b967e4707fe13bf413b6fe54cba7cd0d1a588c2c8cdf7c2d4f80e5d
importance: 4
confidence: 1
---
# Summary

A terminal command checked the Himalaya email CLI version and listed the 15 most recent message envelopes from the default account. The output confirmed Himalaya v2.1.0 with broad protocol support (IMAP, JMAP, SMTP, Gmail, Microsoft Graph, etc.) on macOS aarch64, and displayed a table of recent emails including cron job notifications, shipping alerts, and newsletters.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Build target: macos aarch64
- Listed 15 most recent email envelopes from default account
- Command completed successfully in 1849ms (status ok, no error)
- Task ID: cron:4146a8cc1cca:6ad98ac0abee47f1b82fef8ac9aa9fcf

## Concepts
- Himalaya email CLI
- IMAP/JMAP email client
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
