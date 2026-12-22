---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Cron task queried 5 recent email headers from Gmail account
resource: agentmemory://observation/obs_mxwidmaf_fa7208a1c6c0
tags: ["himalaya email CLI", "envelope listing", "cron task", "commandrun"]
timestamp: 2026-12-21T00:00:13.335405+00:00
source: agentmemory
session_id: local-4765a514ca61d4ba8eed24722c8ab563f8c35d6abe145d9f854865a3f046f708
importance: 3
confidence: 1
---
# Summary

A terminal command ran the himalaya CLI to list the 5 most recent Gmail envelope headers. The command succeeded with exit code 0 and returned a table of emails from December 20, 2026, including messages from Nextdoor, Quora Digest, MyMiniFactory, and two replies from davec@mac.com about Hermes Agent.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 5 2>&1 | tail -20
- Exit code: 0, status: ok, duration: 873ms
- Retrieved 5 emails (IDs 114811-114815) with subjects, senders, dates, and sizes
- Senders include Nextdoor Local News, davec@mac.com, Quora Digest, MyMiniFactory

## Concepts
- himalaya email CLI
- envelope listing
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
