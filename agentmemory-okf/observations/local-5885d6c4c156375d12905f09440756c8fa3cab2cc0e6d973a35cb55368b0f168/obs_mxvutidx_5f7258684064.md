---
type: CommandRun
title: Email envelope search exported to /tmp/env_all.txt
description: Searched himalaya envelopes for accounts default/gmail on 2026-12-19 and 2026-12-20
resource: agentmemory://observation/obs_mxvutidx_5f7258684064
tags: ["himalaya email client", "envelope search", "batch shell scripting", "commandrun"]
timestamp: 2026-12-20T13:00:43.983379+00:00
source: agentmemory
session_id: local-5885d6c4c156375d12905f09440756c8fa3cab2cc0e6d973a35cb55368b0f168
importance: 4
confidence: 1
---
# Summary

Ran a batch himalaya envelope search across two email accounts and two dates, writing prefixed results to /tmp/env_all.txt. The command completed successfully with 167 total lines captured. This appears to be email metadata collection for archival or analysis purposes.

## Facts
- Command iterated over accounts: default, gmail
- Dates searched: 2026-12-19 and 2026-12-20
- Used himalaya envelope search with --page-size 100 --max-width 400
- Results prefixed with account name and saved to /tmp/env_all.txt
- wc -l reported 167 lines; exit code 0

## Concepts
- himalaya email client
- envelope search
- batch shell scripting

## Files
- `/tmp/env_all.txt`

_Importance: 4 · Confidence: 1_
