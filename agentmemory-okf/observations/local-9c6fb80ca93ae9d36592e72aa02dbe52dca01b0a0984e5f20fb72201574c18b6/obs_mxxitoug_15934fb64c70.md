---
type: CommandRun
title: Himalaya Gmail envelope search executed
description: Searched Gmail for emails after 2026-12-18 sorted by date descending
resource: agentmemory://observation/obs_mxxitoug_15934fb64c70
tags: ["email search", "himalaya CLI", "Gmail", "cron task", "commandrun"]
timestamp: 2026-12-21T17:00:29.320374+00:00
source: agentmemory
session_id: local-9c6fb80ca93ae9d36592e72aa02dbe52dca01b0a0984e5f20fb72201574c18b6
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search Gmail envelopes for messages after 2026-12-18, ordered by date descending with a page size of 60. The query completed successfully and returned recent emails including payment notifications, Google Cloud billing alerts, and personal correspondence. The operation is associated with a cron task ID.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 60 "after 2026-12-18 order by date desc"
- Status: ok, duration 1989ms, no error
- Task ID: cron:4146a8cc1cca:47ae7d6da02f4e04bbdc27afde41d2db
- Returned emails dated 2026-12-21 from Google Payments, Google Cloud Platform, Hermes Agent, Nextdoor, Atomm, Quora Digest

## Concepts
- email search
- himalaya CLI
- Gmail
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
