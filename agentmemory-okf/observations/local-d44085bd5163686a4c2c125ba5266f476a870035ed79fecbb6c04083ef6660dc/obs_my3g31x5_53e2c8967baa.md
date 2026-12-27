---
type: CommandRun
title: Himalaya email envelope search across two accounts
description: Searched default and gmail accounts for 2026-12-25 and 2026-12-24
resource: agentmemory://observation/obs_my3g31x5_53e2c8967baa
tags: ["email search", "himalaya CLI", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T20:30:24.377848+00:00
source: agentmemory
session_id: local-d44085bd5163686a4c2c125ba5266f476a870035ed79fecbb6c04083ef6660dc
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya envelope search to list email headers for the default and gmail accounts across two dates. The command completed successfully in 3637ms, returning a table of email IDs, subjects, senders, dates, and sizes before output was truncated.

## Facts
- Tool: terminal; command: himalaya envelope search -s 200 -w 220 --account $acct "date $d"
- Accounts searched: default, gmail; dates: 2026-12-25, 2026-12-24
- Status: ok, is_error: false, duration_ms: 3637, task_id: cron:4146a8cc1cca:f381fa9b7c9149b5babac8c1b4dd44fa
- Output truncated; default account 2026-12-25 showed emails from Instagram, root, USAA, Houston Chronicle, ROCKLER, and cron/syncoid notifications

## Concepts
- email search
- himalaya CLI
- terminal command execution

_Importance: 3 · Confidence: 1_
