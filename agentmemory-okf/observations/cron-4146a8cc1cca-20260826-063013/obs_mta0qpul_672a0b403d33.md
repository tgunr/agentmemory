---
type: CommandRun
title: Run hermes-mail-triage.py: connection OK but 0 emails fetched
description: Mail triage script executed in /tmp with 90s timeout; exit code 0
resource: agentmemory://observation/obs_mta0qpul_672a0b403d33
tags: ["mail triage script", "IMAP fetch", "JSON output", "empty result set", "email filtering", "commandrun"]
timestamp: 2026-08-26T11:36:46.170383+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_063013
importance: 4
confidence: 1
---
# Summary

The Hermes mail triage script was executed from /tmp and completed successfully, reporting a working mailbox connection but zero fetched messages, zero candidates, and zero noise. This indicates either an empty mailbox/filter window or a fetch-criteria issue (e.g., since-date cutoff or filter query), since authentication itself is fine.

## Facts
- Command: cd /tmp && python3 hermes-mail-triage.py 2>&1 | head -200 (timeout 90)
- Exit code 0, no error reported
- Output JSON: connect_ok=true, error=null, fetched=0, candidates=[], noise_count=0, fetched_total_since=0
- Mailbox connection succeeded; no messages were retrieved or classified
- Script lives at /tmp/hermes-mail-triage.py and emits a JSON summary to stdout

## Concepts
- mail triage script
- IMAP fetch
- JSON output
- empty result set
- email filtering

## Files
- `/tmp/hermes-mail-triage.py`

_Importance: 4 · Confidence: 1_
