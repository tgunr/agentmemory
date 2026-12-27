---
type: CommandRun
title: Validated status.tsv TSV records, found 35 valid of 42078 lines
description: Python heredoc validation in /tmp/hermes-music
resource: agentmemory://observation/obs_my45qnqe_3634b7fd5f94
tags: ["TSV validation", "data parsing", "status codes", "Python script execution", "commandrun"]
timestamp: 2026-12-26T08:28:36.134203+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

A Python validation script parsed status.tsv in /tmp/hermes-music, checking for 3 tab-separated fields with a 16-character ID and known status. Only 35 of 42,078 lines were valid, with statuses matched (19), uploaded (9), and subscription (7); results were saved to status_recs.json.

## Facts
- 42078 total lines in status.tsv
- 35 valid records passed validation (3 fields, 16-char ID, known status)
- 42043 bad lines rejected
- Status counts: matched=19, uploaded=9, subscription=7
- 35 unique IDs found
- Valid records written to status_recs.json
- Exit code 0, command auto-approved via saved 'always' approval

## Concepts
- TSV validation
- data parsing
- status codes
- Python script execution

## Files
- `/tmp/hermes-music/status.tsv`
- `/tmp/hermes-music/status_recs.json`

_Importance: 4 · Confidence: 1_
