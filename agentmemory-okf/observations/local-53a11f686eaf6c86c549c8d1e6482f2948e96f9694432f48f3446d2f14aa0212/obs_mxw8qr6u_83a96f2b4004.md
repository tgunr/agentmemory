---
type: CommandRun
title: himalaya envelope list page 2 executed via terminal
description: Listed emails from default mail account using himalaya CLI
resource: agentmemory://observation/obs_mxw8qr6u_83a96f2b4004
tags: ["himalaya email client", "IMAP envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-20T19:30:30.054081+00:00
source: agentmemory
session_id: local-53a11f686eaf6c86c549c8d1e6482f2948e96f9694432f48f3446d2f14aa0212
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list page 2 of envelopes from the default mail account. The command completed successfully in 1.65 seconds and returned a formatted table of email metadata including subjects, senders, dates, and sizes for recent messages.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 40 --page 2 2>& | head -50
- Status: ok, duration: 1652 ms, task_id: cron:4146a8cc1cca:b31d079ce3a041ecb876d56218d2bfe7
- Output is a table of email envelopes with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Emails shown include senders: Wikiloc, root, Harbor Freight, Quora, Apple, Cloudflare, davec@carltontc.com, Amazon.com, Ollama
- Date range spans 2026-12-19 to 2026-12-20; message sizes range from ~8 KiB to ~153 KiB

## Concepts
- himalaya email client
- IMAP envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
