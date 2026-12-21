---
type: CommandRun
title: himalaya email envelope list executed via terminal
description: Listed recent emails from default account using himalaya CLI
resource: agentmemory://observation/obs_mxw4gbhk_4a5bf54e3fba
tags: ["himalaya email CLI", "terminal command execution", "email envelope listing", "commandrun"]
timestamp: 2026-12-20T17:30:24.680174+00:00
source: agentmemory
session_id: local-b0d5250a966c2cdf2b175df26dca6ae6215701465f14683da16b976e22e8e099
importance: 3
confidence: 1
---
# Summary

A terminal command ran the himalaya email CLI to list envelope headers from the default account. The command succeeded and returned a formatted table of recent emails with subjects, senders, dates, and sizes, useful for email triage or inbox review.

## Facts
- Command: cd ~; /opt/homebrew/bin/himalaya envelope list --account default --page-size 45 2&>1 | head -60
- Tool: terminal, status: ok, duration: 1705ms
- Task ID: cron:4146a8cc1cca:b57c760355074883adfd4e4d996eda90
- Output is a table of email envelopes with ID, flags, subject, from, date, and size columns
- Sample senders include Atomm, Bill O'Reilly, Klarna, GoDaddy Renewals, ACME DOLL, Product Hunt Daily, AAA Northeast, Anova Culinary
- Output was truncated after approximately 18 rows

## Concepts
- himalaya email CLI
- terminal command execution
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
