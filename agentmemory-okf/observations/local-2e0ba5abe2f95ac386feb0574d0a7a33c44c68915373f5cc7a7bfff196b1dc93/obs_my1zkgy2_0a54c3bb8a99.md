---
type: CommandRun
title: Email envelope list via himalaya (cron)
description: Cron task checked default account inbox; only header row returned
resource: agentmemory://observation/obs_my1zkgy2_0a54c3bb8a99
tags: ["email automation", "cron job", "himalaya CLI", "commandrun"]
timestamp: 2026-12-24T20:00:17.354561+00:00
source: agentmemory
session_id: local-2e0ba5abe2f95ac386feb0574d0a7a33c44c68915373f5cc7a7bfff196b1dc93
importance: 2
confidence: 1
---
# Summary

A scheduled cron job ran himalaya to list up to 40 email envelopes from the default account, filtering for flagged or subject lines. Only the table header was returned, indicating no matching envelopes were present in the output. The command completed successfully with exit code 0.

## Facts
- Command: himalaya envelope list --account default --page-size 40
- Filtered output for '*' or 'SUBJECT' flags/lines
- Result contained only the table header row (ID, FLAGS, SUBJECT, FROM, DATE, SIZE)
- No email envelopes matched the filter in the returned output
- Exit code 0, no error
- Task ID: cron:4146a8cc1cca:4bc8538d002d4aeb87e8a63a8c052ffc

## Concepts
- email automation
- cron job
- himalaya CLI

_Importance: 2 · Confidence: 1_
