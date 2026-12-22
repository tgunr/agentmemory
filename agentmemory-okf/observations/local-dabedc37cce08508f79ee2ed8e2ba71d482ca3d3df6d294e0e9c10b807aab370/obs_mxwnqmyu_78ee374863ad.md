---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Ran himalaya envelope list on default account showing 60 recent messages
resource: agentmemory://observation/obs_mxwnqmyu_78ee374863ad
tags: ["himalaya CLI", "email envelope listing", "cron email notifications", "commandrun"]
timestamp: 2026-12-21T02:30:18.822628+00:00
source: agentmemory
session_id: local-dabedc37cce08508f79ee2ed8e2ba71d482ca3d3df6d294e0e9c10b807aab370
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list envelopes from the default account, limited to 60 messages. The output displayed a formatted table of recent emails including cron job notifications, shipping updates, marketing messages, and account alerts, with no errors encountered.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -s 60 2&>1 | sed -n '1,80p'
- Tool: terminal, task_id: cron:4146a8cc1cca:fd2ecefc69df499381ac0ac32541e95d
- Status: ok, duration 1526ms, no error
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Emails from cron@pve, Green Tractor Talk, FedEx, IMDb, ROCKLER, USAA, Kickstarter, PwnCNC
- Date range: 2026-12-20 to 2026-12-21

## Concepts
- himalaya CLI
- email envelope listing
- cron email notifications

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
