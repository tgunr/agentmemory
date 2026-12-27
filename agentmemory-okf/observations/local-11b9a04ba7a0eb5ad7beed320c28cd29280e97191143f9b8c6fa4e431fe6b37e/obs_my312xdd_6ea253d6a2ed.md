---
type: CommandRun
title: Himalaya email envelope list retrieved
description: Ran himalaya envelope list against default account
resource: agentmemory://observation/obs_my312xdd_6ea253d6a2ed
tags: ["email client", "himalaya", "envelope list", "cron", "commandrun"]
timestamp: 2026-12-25T13:30:24.241862+00:00
source: agentmemory
session_id: local-11b9a04ba7a0eb5ad7beed320c28cd29280e97191143f9b8c6fa4e431fe6b37e
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list email envelopes using himalaya against the default account with a page size of 30. The command completed successfully in 1322ms, returning a formatted table of recent emails from various senders including financial services, news digests, and system cron notifications.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 30 2>&1 | tail -40
- Tool: terminal, call ID: call_74d21e12001113fc3b98090e
- Task ID: cron:4146a8cc1cca:10718a53edbf460c93c2949f61a5962d
- Duration: 1322 ms, status: ok, no error
- Output includes 30 email envelopes with IDs, subjects, senders, dates, and sizes
- Senders include Chase, Netflix TechBlog, Medium Daily Digest, Kickstarter Pledges, Readwise, Internxt, and cron jobs

## Concepts
- email client
- himalaya
- envelope list
- cron

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
