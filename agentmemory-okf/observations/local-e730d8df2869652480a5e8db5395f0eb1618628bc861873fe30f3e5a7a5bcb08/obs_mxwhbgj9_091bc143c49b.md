---
type: CommandRun
title: Himalaya email envelope search for 2026-12-20
description: Cron task searched emails by date using himalaya CLI
resource: agentmemory://observation/obs_mxwhbgj9_091bc143c49b
tags: ["himalaya CLI", "email envelope search", "cron job", "correo electrónico", "commandrun"]
timestamp: 2026-12-20T23:30:32.949146+00:00
source: agentmemory
session_id: local-e730d8df2869652480a5e8db5395f0eb1618628bc861873fe30f3e5a7a5bcb08
importance: 4
confidence: 1
---
# Summary

A cron job executed a himalaya CLI command to search email envelopes by date (2026-12-20) on the default account. The command completed successfully in ~1.5 seconds, returning a formatted table of email metadata including subjects, senders, timestamps, and message sizes for that day.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default date 2026-12-20
- Tool: terminal, task_id: cron:4146a8cc1cca:53cbdc6400894815b491008dbd1973c1
- Status: ok, duration_ms: 1498, no error
- Output: table of 20+ emails from 2026-12-20 with IDs, subjects, senders, dates, sizes
- Notable senders: ACME DOLL, Product Hunt Daily, U.S. Department of Veterans Affairs, AAA Northeast, Klarna, Bill O'Reilly, GoDaddy Renewals

## Concepts
- himalaya CLI
- email envelope search
- cron job
- correo electrónico

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
