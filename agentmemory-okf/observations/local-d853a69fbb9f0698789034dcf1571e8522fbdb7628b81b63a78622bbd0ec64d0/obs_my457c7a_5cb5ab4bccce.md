---
type: Error
title: Python script failed sorting m4a files by bit_rate (string vs int)
description: Analysis of /tmp/hermes-music disk_files.json and library_export.xml
resource: agentmemory://observation/obs_my457c7a_5cb5ab4bccce
tags: ["type coercion", "ffprobe metadata", "error"]
timestamp: 2026-12-26T08:13:34.726637+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 2
confidence: 1
---
# Summary

A Python analysis script over /tmp/hermes-music/disk_files.json and library_export.xml crashed while sorting m4a files by descending bit_rate because the bit_rate values are strings. The script never reached the planned bit_rate threshold counts or extension breakdown.

## Facts
- m4a file count in disk_files.json: 688
- Script failed at line 20 with TypeError: bad operand type for unary -: 'str'
- bit_rate field in disk_files.json is stored as a string, not an integer
- Command exited with code 1 after 2760ms

## Concepts
- type coercion
- ffprobe metadata

## Files
- `/tmp/hermes-music/disk_files.json`
- `/tmp/hermes-music/library_export.xml`

_Importance: 2 · Confidence: 1_
