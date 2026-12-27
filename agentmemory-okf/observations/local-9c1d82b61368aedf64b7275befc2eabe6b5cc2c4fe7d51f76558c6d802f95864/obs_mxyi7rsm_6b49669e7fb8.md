---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Ran himalaya envelope list against default and gmail accounts with page-size 30
resource: agentmemory://observation/obs_mxyi7rsm_6b49669e7fb8
tags: ["himalaya CLI", "email envelope listing", "terminal command execution", "cron job notifications", "commandrun"]
timestamp: 2026-12-22T09:31:12.886235+00:00
source: agentmemory
session_id: local-9c1d82b61368aedf64b7275befc2eabe6b5cc2c4fe7d51f76558c6d802f95864
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list recent email envelopes from two himalaya accounts (default and gmail), formatting the output to show sender, subject, and date. The command succeeded and returned approximately 30 emails per account, including security alerts, marketing messages, system monitoring warnings from Sanoid/Syncoid, and cron job notifications.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 30 and --account gmail --page-size 30
- Output parsed with awk using '┆' delimiter to print FROM, SUBJECT, DATE columns
- Command completed successfully in 1871ms with no errors
- Task ID: cron:4146a8cc1cca:525c7f708acc4a34885e8269849bf968
- Sample emails include Chase security alert, Readwise Books welcome, Sanoid/Syncoid monitoring warnings, Harbor Freight deals, and cron syncoid-runner notifications
- Email dates range from 2026-12-21 to 2026-12-22 across multiple timezones

## Concepts
- himalaya CLI
- email envelope listing
- terminal command execution
- cron job notifications

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
