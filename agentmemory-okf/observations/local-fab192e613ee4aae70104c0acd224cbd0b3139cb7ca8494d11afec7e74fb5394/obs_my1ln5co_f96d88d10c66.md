---
type: CommandRun
title: Himalaya INBOX envelope search via terminal
description: Ran himalaya envelope search on default INBOX for messages after 2026-12-23
resource: agentmemory://observation/obs_my1ln5co_f96d88d10c66
tags: ["himalaya CLI", "email envelope search", "INBOX search", "cron monitoring", "commandrun"]
timestamp: 2026-12-24T13:30:27.672689+00:00
source: agentmemory
session_id: local-fab192e613ee4aae70104c0acd224cbd0b3139cb7ca8494d11afec7e74fb5394
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to search envelope headers in the default account's INBOX for messages after 2026-12-23, ordered by date descending. The command completed successfully in 1099 ms and returned a list of recent emails spanning financial alerts, system monitoring notifications, cron job reports, and marketing messages.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -m INBOX -s 60 "after 2026-12-23 order by date desc" 2&>1 | tail -40
- Tool status: ok, no error, duration 1099 ms
- Task ID: cron:4146a8cc1cca:b7bbd7fcde284e80928180eee0157094
- Tool call ID: call_908c58b8ffd9cfbc15029e24
- Returned emails included Schwab ETF info from Robinhood, USAA debit alert, Softorino productivity app, Houston Chronicle restaurant picks, sanoid/syncoid monitoring alerts from root, Affinity, ACME DOLL, Beamer for Mac, and cron syncoid-runner reports from davec@carltontc.com

## Concepts
- himalaya CLI
- email envelope search
- INBOX search
- cron monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
