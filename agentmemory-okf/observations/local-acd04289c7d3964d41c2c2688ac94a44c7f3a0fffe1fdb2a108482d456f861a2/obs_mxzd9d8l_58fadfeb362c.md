---
type: CommandRun
title: himalaya envelope list query for default and gmail accounts
description: Terminal command listing recent email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mxzd9d8l_58fadfeb362c
tags: ["himalaya CLI", "email envelope list", "cron", "commandrun"]
timestamp: 2026-12-23T00:00:15.429037+00:00
source: agentmemory
session_id: local-acd04289c7d3964d41c2c2688ac94a44c7f3a0fffe1fdb2a108482d456f861a2
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list recent email envelopes from two himalaya accounts (default and gmail) using the -s 30 flag for sorting. The command completed successfully in ~2.36 seconds. The default account's email listing was captured showing metadata for ~30 messages including cron notifications, newsletters, and shipping updates, while the gmail account output was not fully visible due to truncation.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -s 30; /opt/homebrew/bin/himalaya envelope list --account gmail -s 30
- Duration: 2359 ms, status: ok, no errors
- Task ID: cron:4146a8cc1cca:7a42f5fc7fa94055958393383664db57
- Default account output shows 30 recent emails with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Sample senders include Amazon, LM Studio, Northridge Recommendation Posts, Houston Chronicle, cron jobs from davec@carltontc.com
- Gmail account section header printed but output truncated/not visible in captured result
- Output limited via head -50 per account

## Concepts
- himalaya CLI
- email envelope list
- cron

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
