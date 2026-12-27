---
type: CommandRun
title: Himalaya email envelope list command failed with exit 2
description: Cron task querying gmail and default accounts for 2026-12-24
resource: agentmemory://observation/obs_my3onjts_3ff46552cc96
tags: ["himalaya email CLI", "IMAP envelope listing", "cron scheduled task", "commandrun"]
timestamp: 2026-12-26T00:30:17.632555+00:00
source: agentmemory
session_id: local-a09b7bf537f9aae1243c8a7901183cf9977ab46d9248dd11d7e9faf7a7296b02
importance: 5
confidence: 1
---
# Summary

A scheduled cron task used the himalaya CLI to list email envelopes from gmail (page 2) and both accounts for 2026-12-24. The command returned partial tabular data but exited with code 2, indicating an error occurred during execution. The output was truncated, so the root cause of the failure is not captured.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope list for accounts gmail and default
- Gmail page 2 (page-size 30) and date 2026-12-24 queries for both gmail and default accounts
- Status: error, exit code 2, duration 547 ms, task_id cron:4146a8cc1cca:8b7d20e34d61407fbd0df78d84a7af03
- Partial output shows email rows with IDs, flags, subjects (Merry Christmas, Re: Hermes Agent, Aquamacs 4.0 beta, The Daily Ground Dec 24th), senders (Internxt, davec@mac.com, Quora Digest, Jean-Christophe Helary, Ground News), dates, and sizes
- Output was truncated; full error message not visible beyond exit 2

## Concepts
- himalaya email CLI
- IMAP envelope listing
- cron scheduled task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
