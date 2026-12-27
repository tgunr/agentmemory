---
type: CommandRun
title: Listed default Himalaya mailbox envelopes
description: Terminal command ran himalaya envelope list for account default with page-size 25 and output capped by head -80
resource: agentmemory://observation/obs_mxzkrfeh_cf1b02419fbf
tags: ["Himalaya email CLI", "envelope listing", "cron syncoid backup cleanup notifications", "mailbox triage", "commandrun"]
timestamp: 2026-12-23T03:30:15.353787+00:00
source: agentmemory
session_id: local-2da4e52215ba5139a962bb42eef0c1b60a2224aa1ab44b118cd38d6a0201f16c
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to enumerate the default Himalaya account's recent email envelopes. The output provided an inbox snapshot dominated by cron syncoid cleanup reports plus mixed personal, merchant, news, and political mail.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope list --account default --page-size 25, with stderr merged and output truncated by head -80.
- Mailbox listing shows recent envelope IDs from 370016 down through 370000, with subjects, senders, dates, and sizes; output was truncated after the earliest visible entry.
- Several cron notifications come from davec@carltontc.com via /usr/local/bin/syncoid-runner --cleanup for datasets rpool/ROOT/pve-1, dpool, alpha/music, beta/zips, alpha/documentation, beta/3cl, and alpha/www.
- Other visible mail includes a Smithery Security Team notice, a Klarna payment email, The 713 Evening Houston Chronicle article, Northridge Recommendation Posts, Trending on Nextdoor, Office of Rep. Luttrell, Amazon shipment notifications, Brandon Gill for Congress, and an iOS app announcement.

## Concepts
- Himalaya email CLI
- envelope listing
- cron syncoid backup cleanup notifications
- mailbox triage

_Importance: 3 · Confidence: 1_
