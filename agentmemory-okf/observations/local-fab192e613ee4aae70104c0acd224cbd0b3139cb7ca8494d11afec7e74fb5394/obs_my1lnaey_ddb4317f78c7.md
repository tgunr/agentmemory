---
type: CommandRun
title: Email envelope search via himalaya CLI
description: Searched Junk folder for emails after 2026-12-22 using himalaya envelope search
resource: agentmemory://observation/obs_my1lnaey_ddb4317f78c7
tags: ["himalaya CLI", "email envelope search", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T13:30:34.234430+00:00
source: agentmemory
session_id: local-fab192e613ee4aae70104c0acd224cbd0b3139cb7ca8494d11afec7e74fb5394
importance: 5
confidence: 1
---
# Summary

A terminal command ran the himalaya CLI to search the Junk mail account for envelopes after 2026-12-22 ordered by date descending. The command completed successfully in 1268 ms and returned a table of recent junk emails with IDs, flags, subjects, senders, dates, and sizes. This reflects routine email indexing/search activity using a terminal-based mail client.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope search --account default -m Junk -s 25 "after 2026-12-22 order by date desc"
- Status: ok, duration: 1268 ms, task_id: cron:4146a8cc1cca:b7bbd7fcde284e80928180eee0157094
- Results returned a table of junk emails including subjects from Oprah's Favorites, LinkedIn, Fabletics, Men's Vitality Research
- Emails dated 2026-12-23 to 2026-12-24, sizes ranging from 9.00 KiB to 178.37 KiB

## Concepts
- himalaya CLI
- email envelope search
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
