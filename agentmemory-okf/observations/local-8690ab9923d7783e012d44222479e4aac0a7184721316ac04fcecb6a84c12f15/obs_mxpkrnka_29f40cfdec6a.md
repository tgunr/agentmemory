---
type: CommandRun
title: Himalaya search for urgent Gmail envelopes since 2026-12-13
description: Cron job ran himalaya envelope search on the gmail account
resource: agentmemory://observation/obs_mxpkrnka_29f40cfdec6a
tags: ["himalaya CLI", "email search query", "Gmail account", "cron job", "JSON output", "commandrun"]
timestamp: 2026-12-16T03:32:44.170930+00:00
source: agentmemory
session_id: local-8690ab9923d7783e012d44222479e4aac0a7184721316ac04fcecb6a84c12f15
importance: 2
confidence: 1
---
# Summary

A scheduled cron task queried the Gmail account via the himalaya CLI for envelopes dated after 2026-12-13 with "urgent" in the subject. The search succeeded but returned zero matching envelopes, so there is nothing to process from this run.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --json "after 2026-12-13 and subject urgent"
- Exit code 0, no error
- Output was {"envelopes":[]} — no matching messages
- Duration 551 ms; executed under cron task_id cron:4146a8cc1cca:42eaa1c9a21046b4b4c9c1941923ea42

## Concepts
- himalaya CLI
- email search query
- Gmail account
- cron job
- JSON output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
