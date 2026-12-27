---
type: CommandRun
title: Failed jq parse of hz email JSON files
description: jq could not index array field with string addr
resource: agentmemory://observation/obs_my0ts2qe_22adde388c3a
tags: ["jq", "JSON schema mismatch", "email envelopes", "commandrun"]
timestamp: 2026-12-24T00:30:28.310767+00:00
source: agentmemory
session_id: local-8fe6fa57f67e143c77cb2e6ce8a4e54bdc35656957a8f1a81c054324395a2e52
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to summarize cached email envelopes from two JSON files using jq, but the JSON schema has .from as an array rather than an object. Accessing .addr therefore failed for both files, and no records were produced.

## Facts
- Command processed /tmp/hz-default.json and /tmp/hz-gmail.json
- jq filter accessed .from.addr, but .from is an array in both files
- Both runs errored with "Cannot index array with string (\"addr\")"
- No envelope records were emitted

## Concepts
- jq
- JSON schema mismatch
- email envelopes

## Files
- `/tmp/hz-default.json`
- `/tmp/hz-gmail.json`

_Importance: 2 · Confidence: 1_
