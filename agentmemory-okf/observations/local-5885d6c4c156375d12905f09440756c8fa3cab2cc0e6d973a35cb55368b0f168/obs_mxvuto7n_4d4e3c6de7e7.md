---
type: Error
title: execute_code blocked in unattended session
description: Python snippet to parse /tmp/env_all.txt was not allowed to run
resource: agentmemory://observation/obs_mxvuto7n_4d4e3c6de7e7
tags: ["execute_code blocking", "unattended session security policy", "email log parsing", "error"]
timestamp: 2026-12-20T13:00:51.537679+00:00
source: agentmemory
session_id: local-5885d6c4c156375d12905f09440756c8fa3cab2cc0e6d973a35cb55368b0f168
importance: 4
confidence: 1
---
# Summary

The agent attempted to run a Python snippet via execute_code to analyze email records from /tmp/env_all.txt, but the call was blocked by unattended-session security policy. Because no user is present to approve arbitrary local Python in cron-style sessions, the code did not execute and no data was read or filtered.

## Facts
- execute_code tool call returned status error and made 0 tool calls; duration 0 seconds
- Blocked reason: arbitrary local Python can bypass shell-string approval checks and cron jobs run without a user present to approve
- Blocked code intended to open /tmp/env_all.txt, parse records delimited by | and ┆, deduplicate by acct+id, filter noise senders (Kickstarter, Amazon.com, X, Quora, Medium, etc.), and print sorted candidates
- Suggested remedy: use normal tools instead, or set approvals.cron_mode if the cron profile is intentionally trusted
- No file was read and no data was processed

## Concepts
- execute_code blocking
- unattended session security policy
- email log parsing

## Files
- `/tmp/env_all.txt`

_Importance: 4 · Confidence: 1_
