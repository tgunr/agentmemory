---
type: file_write
title: Write analysis script for email window verification
description: Created /tmp/hermes-verify-analyze.js
resource: agentmemory://observation/obs_mxo9hww4_04f21d6da23e
tags: ["civil date conversion", "regex pattern matching", "email heuristic analysis", "arithmetic date formatting", "file_write"]
timestamp: 2026-12-15T05:29:27.748064+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 5
confidence: 1
---
# Summary

A script was written to analyze email window envelopes from a local Mail store. It performs arithmetic date formatting and uses heuristic pattern matching to flag important or personal communications for verification.

## Facts
- The script implements a custom civil date converter based on Howard Hinnant's algorithm to avoid Date/TZ dependencies.
- Uses regex-based filtering to identify bulk mail, deadlines, and personal/family hints in email headers and summaries.
- Inputs data from /tmp/hermes-verify-window.json and produces /tmp/hermes-verify-window.txt and /tmp/hermes-verify-candidates.json.
- Filters for: (deadline && !bulk) OR family hint OR (personal && !read).

## Concepts
- civil date conversion
- regex pattern matching
- email heuristic analysis
- arithmetic date formatting

## Files
- `/tmp/hermes-verify-analyze.js`
- `/tmp/hermes-verify-window.json`
- `/tmp/hermes-verify-window.txt`
- `/tmp/hermes-verify-candidates.json`

_Importance: 5 · Confidence: 1_
