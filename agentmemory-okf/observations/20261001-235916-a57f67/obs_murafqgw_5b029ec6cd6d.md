---
type: file_write
title: Create Hermes request-dump regime comparison script
description: Python script comparing pre-change failure dumps vs post-change preflight dumps
resource: agentmemory://observation/obs_murafqgw_5b029ec6cd6d
tags: ["Hermes session request dumps", "preflight regime detection", "token estimation len/3.6", "JSON payload analysis", "tool schema size comparison", "file_write"]
timestamp: 2026-10-02T18:19:57.245373+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A helper script was written to compare request dump sizes before and after a regime change in Hermes sessions. It groups dumps by the first preflight entry and reports average tool, schema, and message token metrics. This enables verification that the post-change preflight regime differs in prompt/tool payload size from earlier failure dumps.

## Facts
- Created /tmp/hermes-verify-regime.py (resolved /private/tmp/hermes-verify-regime.py), 1662 bytes, verified write with lint status ok
- Python3 script scans ~/.hermes/sessions/request_dump_*.json, skipping _cron_ dumps and invalid JSON
- Estimates tokens as len(text)/3.6 for serialized tools, messages, and counts tool schema size
- Splits dumps at the first entry whose reason is preflight to form BEFORE (failures) vs AFTER (preflight) regimes
- Outputs per-regime averages for tools/request, schema tokens, message tokens, schema delta percentage, and boundary/newest timestamps

## Concepts
- Hermes session request dumps
- preflight regime detection
- token estimation len/3.6
- JSON payload analysis
- tool schema size comparison

## Files
- `/private/tmp/hermes-verify-regime.py`

_Importance: 4 · Confidence: 1_
