---
type: CommandRun
title: Listed recent Gmail mail via Himalaya envelope command
description: Ran himalaya envelope list for the gmail account and got a mailbox table of recent messages
resource: agentmemory://observation/obs_mxytyyi9_b58e6ee953ed
tags: ["Himalaya CLI", "email mailbox listing", "Gmail", "terminal command", "commandrun"]
timestamp: 2026-12-22T15:00:17.073244+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 2
confidence: 1
---
# Summary

Ran a Himalaya email client command to list recent Gmail envelopes, producing a mailbox listing of subjects, senders, dates, and sizes. This provides a quick view of incoming mail and can help triage or locate specific messages.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 30 2>&1 | tail -40
- Tool was terminal; task_id cron:4146a8cc1cca:88cbcdc12ecf4f66a67b4fa9a6a91696; tool_call_id call_a19050a13f2f0d4da7e0dc06; status ok, no error
- Output is a table with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE for the most recent mail envelopes
- Visible entries include ID 114903 VoIP.ms Low Balance (3.79 KiB), 114902 and 114901 Plex New sign-in notifications (~16.85 KiB), and multiple Re: Hermes Agent threads from davec@mac.com (114900, 114899, 114894, 114893, 114892, 114891)
- Other visible mail: 114898 Makera Christmas CNC Builds (79.16 KiB), 114897 Quora Suggested Spaces (43.50 KiB), 114896 Quora Digest (98.53 KiB), 114895 Shapr3D Terms and Conditions update (19.51 KiB)
- Output was truncated after entry 114891, so the remaining pages/entries were not shown

## Concepts
- Himalaya CLI
- email mailbox listing
- Gmail
- terminal command

_Importance: 2 · Confidence: 1_
