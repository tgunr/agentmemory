---
type: CommandRun
title: Himalaya email client version and envelope list
description: Ran /opt/homebrew/bin/himalaya --version and envelope list for account default
resource: agentmemory://observation/obs_my3sxobm_9ae5e8177358
tags: ["Himalaya email client", "IMAP envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-26T02:30:08.482251+00:00
source: agentmemory
session_id: local-5e7a988530450fb04763acfd0e4f0a75396ea98cd6163a8d83ecc71f47fad983
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to check the Himalaya email client version and list the most recent 25 email envelopes for the default account. The client is v2.1.0 with broad protocol support including IMAP, JMAP, and Gmail. The output shows a mix of automated cron job emails and personal correspondence from late December 2026.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macos aarch64
- Build features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: himalaya envelope list --account default --page-size 25, status ok, 1888ms duration
- Output listed 25 email envelopes with IDs, flags, subjects, senders, dates, and sizes
- Emails include cron syncoid-runner messages from davec@carltontc.com dated 2026-12-25
- Recent emails from 2026-12-26 include subjects about milling machine, Walmart, and Facebook login

## Concepts
- Himalaya email client
- IMAP envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
