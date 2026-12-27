---
type: CommandRun
title: himalaya CLI version check and envelope list
description: Ran himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_my2ekfvt_631e06da4b78
tags: ["himalaya email CLI", "envelope list", "IMAP SMTP JMAP", "macos aarch64", "commandrun"]
timestamp: 2026-12-25T03:00:10.217897+00:00
source: agentmemory
session_id: local-0113c5ea1fdfa3c6e4801e0bd21b9c9a75549fb8c154830127ea667b525a0429
importance: 3
confidence: 1
---
# Summary

The agent executed a terminal command to check the himalaya email CLI version and list the first 20 envelopes from the default account. The output confirmed himalaya v2.1.0 with multiple backend features enabled and displayed a table of recent emails, mostly automated cron notifications and some commercial messages. This matters for understanding the local email tooling environment available to the agent.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macos aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Envelope list for account default returned 20 emails with IDs, subjects, senders, dates, and sizes
- Multiple cron syncoid-runner emails from davec@carltontc.com dated 2026-12-24
- Command completed successfully in 1904ms with no error

## Concepts
- himalaya email CLI
- envelope list
- IMAP SMTP JMAP
- macos aarch64

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
