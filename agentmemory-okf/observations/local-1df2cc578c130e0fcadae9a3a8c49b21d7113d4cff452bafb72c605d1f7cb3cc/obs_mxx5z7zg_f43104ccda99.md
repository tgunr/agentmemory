---
type: CommandRun
title: himalaya Gmail envelope list via cron
description: Terminal command listing filtered Gmail emails, status ok
resource: agentmemory://observation/obs_mxx5z7zg_f43104ccda99
tags: ["himalaya CLI", "Gmail", "cron", "shell pipeline", "email filtering", "commandrun"]
timestamp: 2026-12-21T11:00:52.396479+00:00
source: agentmemory
session_id: local-1df2cc578c130e0fcadae9a3a8c49b21d7113d4cff452bafb72c605d1f7cb3cc
importance: 3
confidence: 1
---
# Summary

A cron-triggered terminal command ran the himalaya CLI to list recent Gmail envelopes, applying a case-insensitive exclude filter to remove promotional/newsletter subjects and capping output at 60 rows. The result is dominated by "Re: Hermes Agent" threads from davec@mac.com spanning December 20-21, 2026, suggesting an active monitored email conversation. The command completed successfully with no errors.

## Facts
- Tool: terminal, duration 1142 ms, status ok, no error
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 120 | grep -viE 'quora|nextdoor|microsoft rewards|...' | head -60
- Task ID: cron:4146a8cc1cca:94819f18c9d74bae9d7e80c7fffe4c41
- Output shows multiple emails with subject "Re: Hermes Agent" from davec@mac.com dated 2026-12-20 to 2026-12-21
- Visible email IDs include 114826, 114823, 114820, 114819, 114818, 114817, 114816, 114814, 114811, 114810, 114808
- Email sizes range approximately 8.02 KiB to 9.61 KiB
- Grep filter excludes newsletters/promotions such as quora, nextdoor, microsoft rewards, kickstarter, usaa, robinhood, fedex, tailscale, and others

## Concepts
- himalaya CLI
- Gmail
- cron
- shell pipeline
- email filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
