---
type: CommandRun
title: jq email extraction failed on flags object schema
description: Command processed /tmp/hz-default.json and /tmp/hz-gmail.json
resource: agentmemory://observation/obs_my0ts7ws_b4270a8c7ab1
tags: ["jq TSV extraction", "email envelope flags schema", "commandrun"]
timestamp: 2026-12-24T00:30:35.020326+00:00
source: agentmemory
session_id: local-8fe6fa57f67e143c77cb2e6ce8a4e54bdc35656957a8f1a81c054324395a2e52
importance: 4
confidence: 1
---
# Summary

The jq filter assumed flags was a string array and tried to join it, but the stored flags are objects with raw and iana fields. This caused parse failures for both mailbox files, while one Quora message still appeared in the gmail output.

## Facts
- Loop attempted jq TSV extraction from /tmp/hz-default.json and /tmp/hz-gmail.json with grep filters for Hermes and cron subjects.
- /tmp/hz-default.json failed because flags is an object with raw and iana fields, not a string array.
- /tmp/hz-gmail.json failed with the same flags schema error.
- One gmail row was still emitted: ID 114969, date 2026-12-24T00:20:04Z, from Quora Suggested Spaces, subject beginning with a Trump/Hegseth quote.
- Command exit code was 0.

## Concepts
- jq TSV extraction
- email envelope flags schema

## Files
- `/tmp/hz-default.json`
- `/tmp/hz-gmail.json`

_Importance: 4 · Confidence: 1_
