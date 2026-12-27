---
type: CommandRun
title: Himalaya email client version check and envelope list
description: Terminal command listing recent emails from default account
resource: agentmemory://observation/obs_mxxo6780_138c9cc03cac
tags: ["himalaya email client", "IMAP email listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T19:30:11.088887+00:00
source: agentmemory
session_id: local-30b78680494afdfdbd58c54a9366622ccef3f5d3b437d0413740a125d35afc2f
importance: 3
confidence: 1
---
# Summary

Ran himalaya to check version and list recent emails from the default account. The email client is installed at /opt/homebrew/bin/himalaya v2.1.0 on macOS aarch64 and successfully returned 20 email envelopes including messages from KSGadgets, ecobee, Subquadratic, Robinhood, and others dated December 20-21, 2026.

## Facts
- himalaya v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64
- Command: /opt/homebrew/bin/himalaya --version followed by envelope list --account default --page-size 20
- Listed 20 recent emails with IDs, flags, subjects, senders, dates, and sizes
- Command completed successfully in 1622ms with no errors

## Concepts
- himalaya email client
- IMAP email listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
