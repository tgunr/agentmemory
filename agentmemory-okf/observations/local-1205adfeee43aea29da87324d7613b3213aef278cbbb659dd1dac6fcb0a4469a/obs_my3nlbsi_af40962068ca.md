---
type: CommandRun
title: Himalaya email search via cron task
description: Searched default account for emails after 2026-12-23 using Himalaya CLI
resource: agentmemory://observation/obs_my3nlbsi_af40962068ca
tags: ["Himalaya CLI email search", "cron scheduled task", "date-based email filtering", "commandrun"]
timestamp: 2026-12-26T00:00:34.290473+00:00
source: agentmemory
session_id: local-1205adfeee43aea29da87324d7613b3213aef278cbbb659dd1dac6fcb0a4469a
importance: 4
confidence: 1
---
# Summary

A cron-triggered task ran a Himalaya CLI command to search the default email account for messages received after 2026-12-23. The search succeeded and returned a table of recent emails, predominantly dated 2026-12-25 (Christmas Day), spanning newsletters, financial notifications, cron job alerts, and marketing messages.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -w 200 -s 50 -p 2 "after 2026-12-23"
- Task ID: cron:4146a8cc1cca:fc27b57125734ebc841cebb77a0d8392 (scheduled/cron job)
- Duration: 1707ms, status: ok, no error
- Results include emails dated 2026-12-25 from senders such as Kickstargogo, Fidelity Investments, USAA, Tractor Supply Company, Robinhood, Harbor Freight, and davec@carltontc.com
- Email IDs observed range from 370224 to 370245 with sizes between ~10 KiB and ~103 KiB

## Concepts
- Himalaya CLI email search
- cron scheduled task
- date-based email filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
