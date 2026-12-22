---
type: CommandRun
title: Himalaya email search for Gmail on 2026-12-20
description: Terminal command searched Gmail envelopes via himalaya CLI
resource: agentmemory://observation/obs_mxwhbh8o_3dd511143a57
tags: ["himalaya email client", "CLI email search", "Gmail envelope search", "commandrun"]
timestamp: 2026-12-20T23:30:33.864765+00:00
source: agentmemory
session_id: local-e730d8df2869652480a5e8db5395f0eb1618628bc861873fe30f3e5a7a5bcb08
importance: 4
confidence: 1
---
# Summary

A terminal command searched Gmail envelopes using the himalaya CLI for date 2026-12-20. The command completed successfully in 861ms and returned a table of emails, with multiple "Re: Hermes Agent" threads from davec@mac.com appearing alongside various newsletters and digests.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail date 2026-12-20 2&>1 | tail -45
- Tool: terminal, status: ok, duration: 861ms, task_id: cron:4146a8cc1cca:53cbdc6400894815b491008dbd1973c1
- Results table shows emails from 2026-12-20 including multiple "Re: Hermes Agent" messages from davec@mac.com
- Other senders include Quora Digest, MyMiniFactory, Kilo Code, Trending on Nextdoor, History, Quora Suggested Spaces
- Output was truncated after showing email ID 114802

## Concepts
- himalaya email client
- CLI email search
- Gmail envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
