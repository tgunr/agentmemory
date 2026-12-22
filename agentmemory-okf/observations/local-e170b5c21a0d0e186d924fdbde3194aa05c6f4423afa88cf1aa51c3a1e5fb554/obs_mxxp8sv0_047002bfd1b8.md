---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list for gmail account showing 15 recent emails
resource: agentmemory://observation/obs_mxxp8sv0_047002bfd1b8
tags: ["himalaya email CLI", "email envelope listing", "Gmail account access", "commandrun"]
timestamp: 2026-12-21T20:00:12.060063+00:00
source: agentmemory
session_id: local-e170b5c21a0d0e186d924fdbde3194aa05c6f4423afa88cf1aa51c3a1e5fb554
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list 15 recent envelopes from a Gmail account. The output displays a formatted table of email metadata including subjects like Hermes Agent replies, Google Payments alerts, and Nextdoor messages. The command completed successfully with exit code 0 in 736ms.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -s 15 2>&1 | tail -40
- Exit code: 0, status: ok, duration: 736ms
- 15 email envelopes listed with ID, flags, subject, from, date, size columns
- Emails include Hermes Agent threads from davec@mac.com, Google AI Studio, Nextdoor, Link wallet, and Google Payments notifications

## Concepts
- himalaya email CLI
- email envelope listing
- Gmail account access

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
