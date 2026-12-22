---
type: CommandRun
title: List Gmail email envelopes via himalaya CLI
description: Cron task fetching recent Gmail message headers
resource: agentmemory://observation/obs_mxwd0pj1_31b116b98f1d
tags: ["himalaya CLI", "email envelope listing", "Gmail", "cron task", "commandrun"]
timestamp: 2026-12-20T21:30:12.925685+00:00
source: agentmemory
session_id: local-a74b66845761bfc2591497f20a1d821ae7b973123fd4429a8e74607357e4c091
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list recent Gmail email envelopes, returning message headers such as subjects, senders, dates, and sizes. The command completed successfully in 807 ms under a cron task, surfacing threads including repeated Re: Hermes Agent messages and various newsletters and receipts.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25, with stderr redirected to stdout and output truncated to last 40 lines
- Account: gmail; page size: 25 emails; timeout: 180 seconds
- Status: ok, is_error: false, duration_ms: 807, task_id: cron:4146a8cc1cca:9087f7f368184902b37cf4d325696bfc, tool_call_id: call_b9ce263876e559a3fb5dd05e
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample messages include multiple Re: Hermes Agent threads from davec@mac.com, Kilo Code receipt, MyMiniFactory winter sale, Quora Digest, Microsoft Rewards, Nextdoor, and History newsletters

## Concepts
- himalaya CLI
- email envelope listing
- Gmail
- cron task

_Importance: 4 · Confidence: 1_
