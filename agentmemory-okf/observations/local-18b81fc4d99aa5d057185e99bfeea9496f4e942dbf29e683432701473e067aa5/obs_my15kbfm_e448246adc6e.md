---
type: CommandRun
title: Himalaya email envelope search for default and gmail
description: Cron-triggered terminal command to list mail metadata for two accounts and dates
resource: agentmemory://observation/obs_my15kbfm_e448246adc6e
tags: ["Himalaya CLI email search", "email envelope metadata", "cron task", "terminal command", "commandrun"]
timestamp: 2026-12-24T06:00:21.730340+00:00
source: agentmemory
session_id: local-18b81fc4d99aa5d057185e99bfeea9496f4e942dbf29e683432701473e067aa5
importance: 2
confidence: 1
---
# Summary

A terminal command used the Himalaya email CLI to search envelope metadata for the default and gmail accounts across two dates. It completed without error, but the captured output was truncated after the first batch, leaving mostly marketing and news message listings.

## Facts
- Terminal command ran under cron task cron:4146a8cc1cca:f934f293624541ada1666006a2471e8e and completed successfully in 4356 ms with no error.
- The command looped over accounts default and gmail and dates 2026-12-23 and 2026-12-24, calling /opt/homebrew/bin/himalaya envelope search with --account, --page-size 100, and date filters, then tail -45.
- Captured output began with default account 2026-12-23 envelope metadata including message IDs, subjects, senders, timestamps, and sizes.
- Examples include ID 370064 MetraTi: Titanium Folding Ruler. 40cm Extended. 11cm Carry from BackerPilot at 2026-12-23 14:17+00:00, 21.96 KiB; ID 370066 My Message of the Day by Bill O'Reilly at 14:20+00:00, 21.96 KiB; and ID 370077 Before you plan 2027 from Adapty Team at 20:00+03:00, 76.52 KiB.
- Onefinity CNC published multiple envelope entries with IDs 370079, 370078, 370081, 370080, and 370083 around 2026-12-23 17:03 and 17:42 UTC.
- The tool output was truncated in the observation, so only the first default account and date batch is visible; gmail and 2026-12-24 results are not shown.

## Concepts
- Himalaya CLI email search
- email envelope metadata
- cron task
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
