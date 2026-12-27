---
type: file_write
title: Write token-usage analyzer script
description: Python script parsing Hermes request dumps to aggregate token counts by role and tool
resource: agentmemory://observation/obs_muqhwsrt_1f88ada1e435
tags: ["token budget analysis", "request dump inspection", "tool schema cost", "file_write"]
timestamp: 2026-10-02T05:01:24.518591+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A diagnostic script was created to analyze real captured Hermes API requests, estimating token consumption across message roles, tool schemas (fixed cost per request), and per-tool/provider breakdowns. It targets recent request dumps and outputs averaged per-request token distribution.

## Facts
- File written to /tmp/hermes-verify-real.py (2156 bytes, lint ok)
- Reads up to 60 most-recent ~/.hermes/sessions/request_dump_*.json files
- Estimates tokens via len(s)/3.6 character heuristic
- Aggregates by role (system/user/assistant/other) and per-tool schema cost
- Groups tools by provider prefix (first underscore-delimited segment)
- Reports averages per request plus distinct tool count and provider breakdown

## Concepts
- token budget analysis
- request dump inspection
- tool schema cost

## Files
- `/tmp/hermes-verify-real.py`

_Importance: 4 · Confidence: 1_
