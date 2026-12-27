---
type: CommandRun
title: Listed 25 email envelopes via himalaya CLI
description: Routine mailbox inspection of default account
resource: agentmemory://observation/obs_mxwu6189_d0f11e983be8
tags: ["himalaya email CLI", "IMAP envelope listing", "cron job email notifications", "syncoid-runner backup reports", "commandrun"]
timestamp: 2026-12-21T05:30:14.841931+00:00
source: agentmemory
session_id: local-ac6f5867aba4826a3ed0181816cae0bf0621841bf0fa60203b1460c9961a81ba
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI email client to list 25 envelopes from the default mail account. The inbox was dominated by automated syncoid-runner cron backup notifications from davec@carltontc.com, mixed with newsletters, shipping alerts, and commercial emails dated December 20-21, 2026. The command completed successfully in 2.3 seconds with no errors.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 2&>1 | tail -40
- Terminal tool call succeeded in 2268 ms with no error; task_id cron:4146a8cc1cca:793c21ccb0b04636afb64fe07bbda2fc
- Output table lists 25 envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Message IDs range from approximately 369785 to 369824
- Many messages are automated cron reports from davec@carltontc.com with subject "Cron <root@pve> /usr/local/bin/syncoid-runner --cleanup --dataset ..."
- Other senders include Northridge Recommendation Posts, Green Tractor Talk, FedEx Delivery Manager, PwnCNC, IMDb, ROCKLER, USAA, Kickstarter Pledges, Houston Chronicle
- Dates span 2026-12-20 to 2026-12-21 in various timezones (+00:00, -06:00, -05:00)
- Email sizes range from roughly 9.7 KiB to 139.3 KiB

## Concepts
- himalaya email CLI
- IMAP envelope listing
- cron job email notifications
- syncoid-runner backup reports

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
