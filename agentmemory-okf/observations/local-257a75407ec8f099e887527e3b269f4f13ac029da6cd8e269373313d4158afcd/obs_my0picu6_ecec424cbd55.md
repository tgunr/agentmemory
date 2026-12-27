---
type: CommandRun
title: Himalaya email envelope list (cron task)
description: Routine inbox scan returning up to 120 recent emails
resource: agentmemory://observation/obs_my0picu6_ecec424cbd55
tags: ["email CLI", "himalaya", "cron automation", "commandrun"]
timestamp: 2026-12-23T22:30:56.382623+00:00
source: agentmemory
session_id: local-257a75407ec8f099e887527e3b269f4f13ac029da6cd8e269373313d4158afcd
importance: 2
confidence: 1
---
# Summary

A scheduled cron task invoked himalaya to list recent email envelopes from the default account, filtering and formatting output. The scan returned a mix of cron job reports, financial alerts, service notifications, and marketing emails from December 23, 2026. No errors occurred.

## Facts
- Command: himalaya envelope list --account default -s 120, piped through grep and awk for formatting
- Output format: ID||Subject||Sender||Date
- Emails shown include cron job notifications (syncoid-runner), USAA debit alert, Sam Houston SmartHub bills, Nextdoor trending, Halo Collar return, Kickstarter, TurboTax, and various marketing/promotional emails
- Date range spans 2026-12-23 around 15:00-21:37 UTC
- Command completed successfully in 1688ms with no error

## Concepts
- email CLI
- himalaya
- cron automation

_Importance: 2 · Confidence: 1_
