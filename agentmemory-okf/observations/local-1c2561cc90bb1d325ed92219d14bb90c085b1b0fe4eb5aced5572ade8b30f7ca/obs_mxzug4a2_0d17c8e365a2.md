---
type: CommandRun
title: Himalaya Gmail Junk folder query returns empty
description: List envelopes via himalaya CLI, no messages found
resource: agentmemory://observation/obs_mxzug4a2_0d17c8e365a2
tags: ["himalaya CLI", "email envelope listing", "Gmail Junk folder", "commandrun"]
timestamp: 2026-12-23T08:01:23.882986+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 2
confidence: 1
---
# Summary

The terminal ran the himalaya CLI to list email envelopes in the Gmail Junk folder with a page size of 25. The result was an empty table showing only column headers, indicating no messages are currently in Junk. The command completed successfully with exit code 0 in roughly two seconds.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail -m Junk --page-size 25 2>&1 | tail -28
- Output table contains only headers (ID, FLAGS, SUBJECT, FROM, DATE, SIZE) with zero rows
- Exit code 0, duration 1981 ms, no error reported
- Task ID: cron:4146a8cc1cca:1cee8bd5de8c4e3da1f43266c3c25744

## Concepts
- himalaya CLI
- email envelope listing
- Gmail Junk folder

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
