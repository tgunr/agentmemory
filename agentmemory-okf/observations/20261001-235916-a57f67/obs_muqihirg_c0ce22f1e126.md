---
type: file_write
title: Created scripts/measure_token_overhead.py for Hermes prompt-cost analysis
description: Skill write_file operation applied successfully; script measures real per-request overhead from captured request dumps
resource: agentmemory://observation/obs_muqihirg_c0ce22f1e126
tags: ["token overhead measurement", "Hermes request dumps", "prompt cost analysis", "tool schema token counting", "Python scripting", "file_write"]
timestamp: 2026-10-02T05:17:31.321995+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A skill was created that writes a Python utility to quantify fixed per-request prompt overhead (tool schemas plus system prompt) using Hermes's real captured request dumps instead of estimates. This matters because that fixed cost dominates spend in long or high-turn sessions, so knowing its size and composition guides optimization.

## Facts
- Script saved to scripts/measure_token_overhead.py via skill_manage write_file; result success=true, operations_applied=1.
- Script reads ~/.hermes/sessions/request_dump_*.json (excluding _cron_ dumps), sorted by mtime descending, last N requests (default 40, configurable via argv).
- Token estimate uses CHARS_PER_TOKEN = 3.6, i.e. len(text)/3.6.
- Parses each dump's request.body, aggregating serialized tool schemas, messages, per-role message sizes, per-tool schema sizes, and system prompt sections.
- System prompt sections split by regex r"\n(?=#{1,3} )" and bucketed by first line up to 55 chars.
- Outputs avg per request: tool schemas, system prompt, conversation, total, and FIXED OVERHEAD percentage; top 15 system sections (if over 40 tok), top 15 distinct tools, and top 15 actually-called tools across all dumps.

## Concepts
- token overhead measurement
- Hermes request dumps
- prompt cost analysis
- tool schema token counting
- Python scripting

## Files
- `scripts/measure_token_overhead.py`

_Importance: 5 · Confidence: 1_
