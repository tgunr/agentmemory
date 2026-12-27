---
type: FileRead
title: Debug dump: desktop dir, messages schema, session_model_usage
description: Read of /tmp/ku_d.txt diagnostic output
resource: agentmemory://observation/obs_mtydwppo_1ea9350f3f63
tags: ["session tracking", "cost accounting", "message schema", "fileread"]
timestamp: 2026-09-12T12:51:49.158286+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Diagnostic file captured desktop directory listing, messages DB schema, and a sample of session_model_usage rows. Useful for understanding session tracking and cost accounting schema.

## Facts
- Desktop dir contains interrupted_turns.json (182 bytes)
- messages table has 24 columns including id, session_id, role, content, tool_calls, timestamp, token_count, observed, active, compacted, _compressed_summary
- session_model_usage sample shows sessions 20260912_071642_47f640 and cron_4146a8cc1cca_20260912_073013
- Models used: deepseek/deepseek-v4-flash-0731, kilo-auto/efficient, kilo-auto/frontier, google/gemma-4-26b-a4b-it, anthropic/claude-sonnet-5
- Billing provider: kilocode, gateway https://api.kilo.ai/api/gateway
- Tasks include approval, chat_completions, compression

## Concepts
- session tracking
- cost accounting
- message schema

## Files
- `/tmp/ku_d.txt`

_Importance: 3 · Confidence: 1_
