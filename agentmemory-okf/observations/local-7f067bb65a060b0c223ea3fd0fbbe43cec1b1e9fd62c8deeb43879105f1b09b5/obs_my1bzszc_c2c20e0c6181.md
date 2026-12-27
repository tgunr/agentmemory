---
type: Error
title: Himalaya email envelope search returns empty JSON, parser fails
description: Terminal command piped himalaya output to python json.load for default and gmail accounts
resource: agentmemory://observation/obs_my1bzszc_c2c20e0c6181
tags: ["himalaya email CLI", "JSON parsing error", "stdin pipe failure", "error"]
timestamp: 2026-12-24T09:00:22.008697+00:00
source: agentmemory
session_id: local-7f067bb65a060b0c223ea3fd0fbbe43cec1b1e9fd62c8deeb43879105f1b09b5
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list recent email envelopes via himalaya for two accounts and parse the JSON output with Python. Both accounts failed with JSONDecodeError because stdin was empty or invalid, indicating himalaya returned no usable JSON output. The error occurred at line 1 column 1, confirming the input stream contained no parseable data.

## Facts
- Tool: terminal, exit code 1, is_error true, duration 369ms
- Command searched himalaya envelopes for accounts "default" and "gmail" after 2026-12-23, ordered by date desc
- Python json.load(sys.stdin) raised JSONDecodeError: "Expecting value: line 1 column 1 (char 0)" for both accounts
- himalaya produced no valid JSON on stdin, causing the pipe to fail identically for default and gmail

## Concepts
- himalaya email CLI
- JSON parsing error
- stdin pipe failure

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
