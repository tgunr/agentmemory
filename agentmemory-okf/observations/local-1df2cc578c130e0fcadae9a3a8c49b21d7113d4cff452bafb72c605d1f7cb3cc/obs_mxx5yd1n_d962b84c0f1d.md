---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list --account gmail --page-size 30
resource: agentmemory://observation/obs_mxx5yd1n_d962b84c0f1d
tags: ["himalaya email CLI", "email envelope listing", "Gmail account access", "commandrun"]
timestamp: 2026-12-21T11:00:12.299397+00:00
source: agentmemory
session_id: local-1df2cc578c130e0fcadae9a3a8c49b21d7113d4cff452bafb72c605d1f7cb3cc
importance: 4
confidence: 1
---
# Summary

The agent executed the himalaya email CLI to enumerate envelopes from a Gmail account, returning a formatted table of recent email headers. The command succeeded in 836ms with no errors, surfacing threads such as "Re: Hermes Agent" alongside Quora and Tailscale messages. This confirms programmatic access to the Gmail account via the himalaya terminal client for email enumeration.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 30 2&>1 | head -50
- Tool: terminal, duration 836ms, status ok, error_message null
- Task ID: cron:4146a8cc1cca:94819f18c9d74bae9d7e80c7fffe4c41
- Output displays email envelope table with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Recent emails include Re: Hermes Agent threads from davec@mac.com, Quora Digest, Team Tailscale welcome, Nextdoor Local News
- Email dates span 2026-12-20 to 2026-12-21 with various timezone offsets

## Concepts
- himalaya email CLI
- email envelope listing
- Gmail account access

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
