---
type: CommandRun
title: himalaya envelope list executed for default and gmail accounts
description: Terminal command listing email envelopes from two mail accounts
resource: agentmemory://observation/obs_mxyzcvza_f48ae3c92d57
tags: ["himalaya email CLI", "envelope listing", "cron job notifications", "email pagination", "commandrun"]
timestamp: 2026-12-22T17:31:05.062795+00:00
source: agentmemory
session_id: local-522d374b5d395986c1ca91508cca8125cbc5129a3eaf66a6ec74c333235566d0
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list email envelopes from the default and gmail accounts with pagination. The command completed successfully in 1.5 seconds, returning metadata including IDs, subjects, senders, dates, and sizes for approximately 30 messages. The output reveals system cron job notifications alongside commercial emails from Amazon, Prime Video, and other senders, all dated December 21, 2026.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 30 --page 3 and --account gmail --page-size 30 --page 2
- Status: ok, is_error: false, duration_ms: 1562, task_id: cron:4146a8cc1cca:1828b38e02244bdf84b95446e4fb8262
- Default account page 3 shows emails dated 2026-12-21 from Amazon.com, Prime Video, davec@carltontc.com, BackerHome, AAA Visa Signature, A & D Propane, Military Star, ACME DOLL, Brian Roemmele Report
- Cron emails from root@pve running syncoid-runner --cleanup on datasets beta/zips, alpha/www, beta/3cl are present
- Output truncated after 40 lines via head; Gmail account page 2 output not fully visible

## Concepts
- himalaya email CLI
- envelope listing
- cron job notifications
- email pagination

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
