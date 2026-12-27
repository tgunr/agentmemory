---
type: CommandRun
title: Check himalaya email client version and configured accounts
description: Terminal command executed successfully with exit code 0
resource: agentmemory://observation/obs_my24x78d_c16acfc54075
tags: ["himalaya email client", "IMAP SMTP account configuration", "macOS Homebrew", "commandrun"]
timestamp: 2026-12-24T22:30:09.373348+00:00
source: agentmemory
session_id: local-2774d62f55fb5d991f20d9b78311937cb1375c7bee2ab79ba8a42a1aa37bff3d
importance: 3
confidence: 1
---
# Summary

Ran himalaya --version and himalaya account list to verify the email client installation and configured accounts. The command completed successfully, showing himalaya v2.1.0 with multiple backend support and two IMAP/SMTP accounts, with "default" designated as the default account.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Enabled backends: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two accounts configured: default (imap, smtp, set as default) and gmail (imap, smtp, not default)

## Concepts
- himalaya email client
- IMAP SMTP account configuration
- macOS Homebrew

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
