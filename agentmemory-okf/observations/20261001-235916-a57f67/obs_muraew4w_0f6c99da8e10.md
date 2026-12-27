---
type: CommandRun
title: Analyzed Hermes request dump JSON files by reason
description: 744 total dumps in ~/.hermes/sessions/ across 3 reason categories
resource: agentmemory://observation/obs_muraew4w_0f6c99da8e10
tags: ["request dump diagnostics", "Hermes session logging", "commandrun"]
timestamp: 2026-10-02T18:19:17.932103+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

A diagnostic Python script counted and categorized all request dump files in ~/.hermes/sessions/. The vast majority (590) are preflight dumps, with 83 from exhausted retries and 71 from non-retryable client errors. The data spans Jun 10 to Oct 2, indicating long-running session activity.

## Facts
- 744 total request_dump_*.json files found in ~/.hermes/sessions/
- Reasons: preflight=590, max_retries_exhausted=83, non_retryable_client_error=71
- Newest dumps are preflight (Oct 2 13:19); oldest are non_retryable_client_error (Jun 10)
- Command auto-approved despite security scan flag about nested executable body

## Concepts
- request dump diagnostics
- Hermes session logging

## Files
- `~/.hermes/sessions/`

_Importance: 3 · Confidence: 1_
