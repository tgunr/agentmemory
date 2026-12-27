---
type: CommandRun
title: himalaya Gmail envelope list executed
description: Terminal listed 15 recent emails from Gmail account via CLI
resource: agentmemory://observation/obs_mxxhqrkw_6c780ee1c8cb
tags: ["himalaya", "email CLI", "Gmail", "envelope list", "commandrun"]
timestamp: 2026-12-21T16:30:13.280777+00:00
source: agentmemory
session_id: local-fc5b381168f265ffdad26b73083e899e8e164b9350f8f6c050e5944654af0a0e
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list 15 recent email envelopes from the Gmail account. The command completed successfully in 819ms, returning a table of messages including Google Payments notifications, Google Cloud Platform billing alerts, Nextdoor, Quora Digest, and Atomm emails dated 2026-12-21.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15
- Tool: terminal, task_id: cron:4146a8cc1cca:f2a7f32a04c94fe7a05bf4d951f70e4a
- Duration: 819ms, status: ok, no error
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Senders observed: Trending on Nextdoor, davec@mac.com, Google Payments, Google Cloud Platform/Firebase/APIs, Quora Digest, Atomm
- Email dates: 2026-12-21, times between 06:49-08:00 and 16:11+00:00

## Concepts
- himalaya
- email CLI
- Gmail
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
