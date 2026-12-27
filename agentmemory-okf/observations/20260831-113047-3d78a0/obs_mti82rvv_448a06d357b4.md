---
type: FileRead
title: Read fetch_all.py Abacus.ai export script
description: First 12 lines of 50-line Python script for fetching conversation history
resource: agentmemory://observation/obs_mti82rvv_448a06d357b4
tags: ["API data export", "throttled resumable downloads", "fileread"]
timestamp: 2026-09-01T05:24:15.398438+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 3
confidence: 1
---
# Summary

Read the first 12 lines of fetch_all.py, a Python script that exports Abacus.ai conversation history in a throttled, resumable manner. The script references an API key which was stripped as a secret. Only the beginning of the file was shown; reading should continue from offset 13 to capture the full implementation.

## Facts
- Script fetches ALL Abacus.ai deployment conversations to /tmp/abacus-export/full/
- Script is throttled, resumable (skips files already present), prints progress
- Reads conversation list from /tmp/abacus-export/all_convs.json
- Uses Abacus API v1 at https://api.abacus.ai/api/v1
- Output truncated at line 13 of 50 total lines; file size 1862 bytes

## Concepts
- API data export
- throttled resumable downloads

## Files
- `/tmp/abacus-export/fetch_all.py`

_Importance: 3 · Confidence: 1_
