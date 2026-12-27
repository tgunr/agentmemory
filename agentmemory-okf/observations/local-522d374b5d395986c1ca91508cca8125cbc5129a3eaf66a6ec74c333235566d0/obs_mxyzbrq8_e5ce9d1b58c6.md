---
type: CommandRun
title: List emails via himalaya CLI envelope command
description: Ran himalaya envelope list for default account, page size 25
resource: agentmemory://observation/obs_mxyzbrq8_e5ce9d1b58c6
tags: ["himalaya email CLI", "envelope list", "command line email", "commandrun"]
timestamp: 2026-12-22T17:30:12.896643+00:00
source: agentmemory
session_id: local-522d374b5d395986c1ca91508cca8125cbc5129a3eaf66a6ec74c333235566d0
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list envelope headers for the default account. The command succeeded in 1210ms and returned a table of recent emails dated 2026-12-22, showing IDs, subjects, senders, dates, and sizes before output truncation.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 2&>1 | head -60
- Tool status: ok, duration 1210ms, no error
- Output lists email envelopes with IDs 369980 down to 369962+, dates from 2026-12-22
- Senders include Amazon.com, DAV, Kickstargogo, ACME DOLL, AAA Insurance, GoDaddy Renewals, and others
- Output was truncated after approximately 19 email rows

## Concepts
- himalaya email CLI
- envelope list
- command line email

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
