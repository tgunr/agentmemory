---
type: CommandRun
title: himalaya junk folder envelope list for gmail and default accounts
description: Cron task listing Junk mail via himalaya CLI
resource: agentmemory://observation/obs_mxxbc5y4_6f934577eba3
tags: ["himalaya email CLI", "junk folder", "cron job", "envelope list", "commandrun"]
timestamp: 2026-12-21T13:30:54.364925+00:00
source: agentmemory
session_id: local-ba9bf5291be881abaeae030090b56f713a46ceee0ccc58a5501e9ed26b5812af
importance: 3
confidence: 1
---
# Summary

A scheduled cron task used the himalaya email CLI to list envelopes in the Junk folder for two accounts. The gmail account had no junk mail, while the default account contained 15 flagged junk emails from retailers and services dated 2026-12-20 to 2026-12-21. The command completed successfully with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -m Junk --page-size 15 and --account default -m Junk --page-size 15
- Exit code 0, no error, duration 1563 ms
- Gmail Junk folder: empty (no rows)
- Default account Junk: 15 messages, IDs 267639–267653, all flagged with `*`
- Junk senders include Arduino Official Store, Temu, Amazon.com, Fabletics, SiriusXM, BlueLume Eyewear, 4Patriots, History Facts, Trending Kickstarters
- Dates range from 2026-12-20 to 2026-12-21 across multiple timezones (+00:00, -05:00, +01:00)
- Task ID: cron:4146a8cc1cca:dd6ad87e06434ed7a086bd4fe5e5bce2

## Concepts
- himalaya email CLI
- junk folder
- cron job
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
