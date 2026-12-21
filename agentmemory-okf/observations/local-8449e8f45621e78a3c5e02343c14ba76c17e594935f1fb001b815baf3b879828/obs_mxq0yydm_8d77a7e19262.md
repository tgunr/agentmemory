---
type: Search
title: Himalaya email search for "body urgent" returns one envelope
description: Mail search on default account found 1 matching message
resource: agentmemory://observation/obs_mxq0yydm_8d77a7e19262
tags: ["himalaya CLI", "email envelope search", "mail search query", "cron task", "search"]
timestamp: 2026-12-16T11:06:18.634263+00:00
source: agentmemory
session_id: local-8449e8f45621e78a3c5e02343c14ba76c17e594935f1fb001b815baf3b879828
importance: 2
confidence: 1
---
# Summary

The terminal ran a Himalaya CLI envelope search against the default account for messages containing "body urgent" and returned a single envelope (ID 368432) from Oldster Magazine. The message matched but carries no flags, and its large size of 135.64 KiB may be relevant for follow-up retrieval.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default 'body urgent'
- Exit code 0, duration 1560 ms, no error
- Result ID 368432 has no flags set
- Subject: "This is Almost 52: Rabbi Danya Ruttenberg Responds to The Oldster Magazine Questionnaire"
- From: "Sari Botton from Oldster Magazine"
- Date: 2026-12-09 12:31+00:00; size: 135.64 KiB
- Executed under cron task ID cron:4146a8cc1cca:de916f6c78cd45719f24c35c98d8f3be

## Concepts
- himalaya CLI
- email envelope search
- mail search query
- cron task

_Importance: 2 · Confidence: 1_
