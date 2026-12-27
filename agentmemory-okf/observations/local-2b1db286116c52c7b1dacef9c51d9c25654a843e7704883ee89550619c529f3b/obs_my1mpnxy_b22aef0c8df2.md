---
type: CommandRun
title: Himalaya email search queries failed with syntax errors
description: Cron task scanned default and gmail accounts using free-text queries unsupported by himalaya
resource: agentmemory://observation/obs_my1mpnxy_b22aef0c8df2
tags: ["himalaya email CLI", "mail search query syntax", "CLI parsing error handling", "cron automation", "commandrun"]
timestamp: 2026-12-24T14:00:24.694120+00:00
source: agentmemory
session_id: local-2b1db286116c52c7b1dacef9c51d9c25654a843e7704883ee89550619c529f3b
importance: 2
confidence: 1
---
# Summary

A cron job attempted to scan email accounts for deadline and urgency terms using free-text himalaya queries, but the CLI rejected all queries at parse time. The task produced no usable email data and needs query syntax such as subject/body/date filters or shell quoting adjustments to work.

## Facts
- Command looped over accounts default and gmail, running /opt/homebrew/bin/himalaya envelope search --account $acct -- with queries: deadline, "due today", urgent, "action required", expires.
- Every query failed with "cannot parse search emails query" errors; himalaya expects structured filters such as not, date, after, from, to, subject, body, flag, or nested filters, so bare keywords like urgent and expires are invalid.
- No emails were returned; output contained only parser errors for both accounts, and exit code was 0 because the grep/head pipeline masked the failures.
- Tool call ran in /private/tmp, duration 7161 ms, under task cron:4146a8cc1cca:f093b80837764c54a8978e030d7caece.

## Concepts
- himalaya email CLI
- mail search query syntax
- CLI parsing error handling
- cron automation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
