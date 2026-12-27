---
type: CommandRun
title: Himalaya email envelope search across default and gmail accounts
description: Ran via terminal as part of cron task cron:4146a8cc1cca:ec49f56f761c4144bc36cbec6f75f0d0
resource: agentmemory://observation/obs_mxzb6gg0_960a52fdd66a
tags: ["Himalaya CLI", "email envelope search", "cron task", "commandrun"]
timestamp: 2026-12-22T23:02:00.384638+00:00
source: agentmemory
session_id: local-8c83971223fc4e7c2d451302629c5dbbdf93ada9b30958f6a752574af7782578
importance: 5
confidence: 1
---
# Summary

A terminal command searched email envelopes using the Himalaya CLI across two accounts for messages after 2026-12-15 excluding a specific sender and many newsletter/marketing domains. Results were piped through grep and cut to show ID, flags, subject, from, date, and size columns. The command succeeded with no errors, returning a list of recent emails for the default account before output was truncated.

## Facts
- Tool: terminal, command ran in /tmp looping over accounts "default" and "gmail"
- Binary used: /opt/homebrew/bin/himalaya envelope search with flags --account, -s 60, -w 200
- Search query: after 2026-12-15 and not from davec, with extensive sender exclusions filtered via grep
- Output truncated but visible results include emails from X, PayPal, Apple, Cloudflare, Instagram, Shop, Sub Club, and others dated 2026-12-15 to 2026-12-20
- Command completed successfully: is_error false, status ok, duration_ms 2538, no error_message

## Concepts
- Himalaya CLI
- email envelope search
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
