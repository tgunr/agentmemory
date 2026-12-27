---
type: CommandRun
title: Himalaya email CLI version check and envelope listing
description: Terminal command ran himalaya --version and envelope list on default account
resource: agentmemory://observation/obs_my2bcnpi_1f880959a639
tags: ["himalaya email client", "IMAP envelope listing", "terminal command", "commandrun"]
timestamp: 2026-12-25T01:30:08.262394+00:00
source: agentmemory
session_id: local-a8b84040e9ec95f33ea5dbb3be64d33f8f69557a38907a7d7e24a799c847250d
importance: 3
confidence: 1
---
# Summary

A terminal command verified the himalaya email CLI version and retrieved the 20 most recent email envelopes from the default account. The output confirms himalaya v2.1.0 is installed on macOS aarch64 with multiple mail protocol and backend features enabled, and displays a formatted table of recent emails including ID, subject, sender, date, and size.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Listed 20 recent email envelopes from default account, IDs 370201 down to 370186
- Most recent email: ID 370201, subject "The most fascinating and controversial Houstonians", from "The 713 Evening | Houston Chronicle", dated 2026-12-24 19:10-05:00
- Command completed in 1778ms with no error

## Concepts
- himalaya email client
- IMAP envelope listing
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
