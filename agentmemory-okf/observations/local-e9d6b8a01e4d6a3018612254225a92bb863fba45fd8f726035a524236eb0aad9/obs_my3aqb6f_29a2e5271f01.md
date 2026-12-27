---
type: CommandRun
title: Himalaya email list cron job failed during JSON parsing
description: Terminal command exited with code 1 while parsing tri_parse.py
resource: agentmemory://observation/obs_my3aqb6f_29a2e5271f01
tags: ["Himalaya CLI email envelope export", "JSON parsing TypeError in Python script", "cron job automation", "commandrun"]
timestamp: 2026-12-25T18:00:31.767595+00:00
source: agentmemory
session_id: local-e9d6b8a01e4d6a3018612254225a92bb863fba45fd8f726035a524236eb0aad9
importance: 4
confidence: 1
---
# Summary

A cron-triggered terminal command used himalaya to export email envelopes for default and gmail accounts to /tmp JSON files, then ran python3 /tmp/tri_parse.py. The parser crashed because e["id"] was a string rather than an object/dict, causing int() to fail with a TypeError. Only one default item was processed before the failure.

## Facts
- Command ran: /opt/homebrew/bin/himalaya --json envelope list --account default --page-size 45 > /tmp/tri_default.json; himalaya --json envelope list --account gmail --page-size 25 > /tmp/tri_gmail.json; python3 /tmp/tri_parse.py
- Exit code: 1, status: error, duration: 1834 ms
- Traceback: TypeError at /tmp/tri_parse.py line 7: i = int(e["id"]) - string indices must be integers, not 'str'
- Partial output: ===== default items: 1 before the error occurred
- Task ID: cron:4146a8cc1cca:a2e2bc3a22d341f997a4a0c232fc8184

## Concepts
- Himalaya CLI email envelope export
- JSON parsing TypeError in Python script
- cron job automation

## Files
- `/tmp/tri_parse.py`
- `/tmp/tri_default.json`
- `/tmp/tri_gmail.json`
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
