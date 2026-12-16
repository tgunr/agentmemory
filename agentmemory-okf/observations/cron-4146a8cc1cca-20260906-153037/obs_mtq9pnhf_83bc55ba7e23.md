---
type: CommandRun
title: Read email message using himalaya
description: Fetching message ID 112092 from INBOX via IMAP
resource: agentmemory://observation/obs_mtq9pnhf_83bc55ba7e23
tags: ["IMAP", "email headers", "DKIM", "SPF", "DMARC", "commandrun"]
timestamp: 2026-09-06T20:32:11.802701+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_153037
importance: 2
confidence: 1
---
# Summary

The user attempted to read a specific email message using the himalaya CLI tool. The output shows the raw email headers, including routing information and security authentication results.

## Facts
- Command executed: TZ=UTC; himalaya message read --account default --folder INBOX 112092
- Message recipient: davec@polymicro.net
- Sender domain: taskade.com via Amazon SES
- Authentication results: SPF, DKIM, and DMARC all passed

## Concepts
- IMAP
- email headers
- DKIM
- SPF
- DMARC

## Files
- `N/A`

_Importance: 2 · Confidence: 1_
