---
type: CommandRun
title: Gmail envelope search via Himalaya CLI
description: Attempting to retrieve Gmail metadata for 2026-12-14
resource: agentmemory://observation/obs_mxo8ouos_2cd5ba51df22
tags: ["CLI timeout", "himalaya envelope search", "Gmail API", "commandrun"]
timestamp: 2026-12-15T05:06:51.868559+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 4
confidence: 1
---
# Summary

The attempt to search Gmail envelopes for the specified date failed because the operation exceeded the 25-second timeout limit. As a result, no data was captured in the temporary JSON or log files.

## Facts
- Command used: himalaya envelope search --account gmail --json
- Command was wrapped in a 25-second timeout
- Exit code 124 indicates the command timed out
- Output files /tmp/gmail.json and /tmp/gmail.log are empty (0 bytes)

## Concepts
- CLI timeout
- himalaya envelope search
- Gmail API

## Files
- `/tmp/gmail.json`
- `/tmp/gmail.log`

_Importance: 4 · Confidence: 1_
