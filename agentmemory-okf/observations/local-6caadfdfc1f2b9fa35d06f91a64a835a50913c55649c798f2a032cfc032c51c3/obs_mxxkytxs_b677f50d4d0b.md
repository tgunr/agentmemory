---
type: CommandRun
title: himalaya email search across default and gmail accounts
description: Searched envelopes after 2026-12-19; 112 lines for default account, last 60 shown for gmail
resource: agentmemory://observation/obs_mxxkytxs_b677f50d4d0b
tags: ["himalaya CLI", "email search", "terminal command", "邮件搜索", "commandrun"]
timestamp: 2026-12-21T18:00:28.432179+00:00
source: agentmemory
session_id: local-6caadfdfc1f2b9fa35d06f91a64a835a50913c55649c798f2a032cfc032c51c3
importance: 5
confidence: 1
---
# Summary

Ran a terminal command using himalaya CLI to search email envelopes dated after 2026-12-19 across two accounts. The default account returned 112 lines of results; the gmail account's last 60 results were displayed, revealing a mix of payment notifications, billing alerts, newsletters, and personal correspondence. No errors occurred.

## Facts
- Tool: terminal, duration_ms: 2523, status: ok, is_error: false
- Command searched default account with page-size 500 after 2026-12-19, piped to wc -l (output: 112)
- Command searched gmail account with page-size 500 after 2026-12-19, piped to tail -60
- Results include Google Payments notices, Atomm newsletters, GCP/Firebase billing alerts, Quora Digest, VoIP.ms low balance, Hermes Agent threads, and a GitHub PR notification
- Sender 姜廷瑞 appears in results (Chinese name present)
- Task ID: cron:4146a8cc1cca:bece2bb11b444fd58ab9292882183b7b

## Concepts
- himalaya CLI
- email search
- terminal command
- 邮件搜索

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
