---
type: CommandRun
title: himalaya version check and envelope listing for default and gmail accounts
description: Post-tool-call observation of terminal command execution
resource: agentmemory://observation/obs_my3cv0ll_1fcda4fa6f2f
tags: ["himalaya email client", "IMAP envelope listing", "Gmail account integration", "commandrun"]
timestamp: 2026-12-25T19:00:10.569681+00:00
source: agentmemory
session_id: local-d866d8c6c1b946f21dc06d4e7c18355d871abdf7ab7536cb6b17a7f437703ec3
importance: 3
confidence: 1
---
# Summary

A terminal command was run to verify the himalaya email client installation and list recent envelopes from two accounts (default and gmail). The output confirms himalaya v2.1.0 is installed on macOS aarch64 with multiple protocol backends. Both account listings succeeded, showing recent emails from various senders dated December 25, 2026.

## Facts
- Command executed: /opt/homebrew/bin/himalaya --version; envelope list --account default --page-size 10; envelope list --account gmail --page-size 10
- himalaya v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir; build: macos aarch64
- Default account envelope list returned 10 emails including Nextcloud login alert, Canva Pro reminder, VEVOR promotion, Etsy, ReciMe, etc. dated 2026-12-25
- Gmail account envelope list returned emails from davec@mac.com (Re: Hermes Agent), Quora, and Boulanouar Walid dated 2026-12-25
- Command completed successfully with status ok, duration 2428ms, no error message
- Task ID: cron:4146a8cc1cca:590ac544fde24e6599d7d4d3aadcc13e

## Concepts
- himalaya email client
- IMAP envelope listing
- Gmail account integration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
