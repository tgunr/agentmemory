---
type: CommandRun
title: Himalaya Gmail envelope search for 2026-12-20
description: Terminal command searched Gmail envelopes dated 2026-12-20 using himalaya CLI
resource: agentmemory://observation/obs_mxxn4ifg_fcd68d7db2f4
tags: ["email envelope search", "himalaya CLI", "Gmail IMAP", "commandrun"]
timestamp: 2026-12-21T19:00:52.684515+00:00
source: agentmemory
session_id: local-41d39e66a3489b9c7d8511937efb61ede10c6de6023835647314ffec8df59a5a
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search Gmail envelope headers for emails dated 2026-12-20. The query returned successfully, displaying approximately 30 email entries with IDs, flags, subjects, senders, dates, and sizes, dominated by "Re: Hermes Agent" threads from davec@mac.com alongside various newsletter and notification emails.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope search -s 40 --account gmail "date 2026-12-20" 2>&1 | head -30
- Status: ok, no error, duration 1284 ms
- Task ID: cron:4146a8cc1cca:e6b220a6c719404f9d40b47540541f9c
- Tool call ID: call_59b3d9369c147623fa0b4986
- Results included multiple "Re: Hermes Agent" emails from davec@mac.com, plus newsletters from Nextdoor, Quora, MyMiniFactory, Kilo Code, Microsoft Rewards, and VoIP.ms
- Search limited to 40 results with head -30, emails from 2026-12-20 across various times and timezones

## Concepts
- email envelope search
- himalaya CLI
- Gmail IMAP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
