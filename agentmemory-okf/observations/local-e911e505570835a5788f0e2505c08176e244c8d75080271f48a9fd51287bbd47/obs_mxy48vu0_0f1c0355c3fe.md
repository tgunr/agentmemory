---
type: CommandRun
title: Himalaya email client version and envelope list
description: Ran himalaya --version and envelope list on macOS default account
resource: agentmemory://observation/obs_mxy48vu0_0f1c0355c3fe
tags: ["Himalaya email client", "IMAP/JMAP envelope listing", "macOS Homebrew package", "commandrun"]
timestamp: 2026-12-22T03:00:10.152836+00:00
source: agentmemory
session_id: local-e911e505570835a5788f0e2505c08176e244c8d75080271f48a9fd51287bbd47
importance: 3
confidence: 1
---
# Summary

The agent checked the installed himalaya email client version and retrieved a list of recent email envelopes from the default account. The output confirms himalaya v2.1.0 is installed with IMAP, JMAP, and Gmail support, and displays 15 recent messages ranging from system cron alerts to commercial emails.

## Facts
- Himalaya v2.1.0 build on macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Listed 15 envelopes from the default account showing ID, flags, subject, from, date, and size
- Emails include cron jobs from root@pve, D-Wave SEC filing, Houston Chronicle, Prime Video, Amazon orders, and Facebook Marketplace
- Command completed successfully in 1946ms with no error

## Concepts
- Himalaya email client
- IMAP/JMAP envelope listing
- macOS Homebrew package

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
