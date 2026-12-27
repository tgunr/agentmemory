---
type: CommandRun
title: Himalaya email envelope search executed
description: Searched emails after 2026-12-22 via terminal, returned 50 results
resource: agentmemory://observation/obs_my1d2fix_306adef5a0c0
tags: ["himalaya CLI", "email envelope search", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T09:30:24.153597+00:00
source: agentmemory
session_id: local-6b77848c70b00a6854819f4b3a7b37379491b644701a62d5b5334a7b63fd19f8
importance: 3
confidence: 1
---
# Summary

A terminal command searched the default email account using himalaya CLI for envelopes after 2026-12-22, limiting to 50 results. The command completed successfully in 1.1 seconds and returned a formatted table of email headers spanning senders such as security alerts, cron job notifications, retail promotions, and financial institutions.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope search -s 50 --account default "after 2026-12-22"
- Status: ok, duration: 1113 ms, no error
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample senders include Smithery Security Team, Klarna, davec@carltontc.com, Houston Chronicle, Polymaker, USAA, Fidelity Investments, Bill O'Reilly, Harbor Freight
- Dates range from 2026-12-22 to 2026-12-23 with various timezone offsets

## Concepts
- himalaya CLI
- email envelope search
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
