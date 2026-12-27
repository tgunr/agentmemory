---
type: CommandRun
title: Inspect gateway_routing and recent sessions in state.db
description: Query of ~/.hermes/state.db gateway_routing table and sessions overview
resource: agentmemory://observation/obs_mtydoaeq_3a71ced03a1a
tags: ["SQLite state inspection", "gateway routing", "session metadata", "commandrun"]
timestamp: 2026-09-12T12:45:16.074936+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Ran SQLite queries against ~/.hermes/state.db to inspect gateway routing and recent non-cron sessions. The top routing entry maps a Telegram DM for Dave Carlton to session 20260813_141806_679d91d8 with 50561 last prompt tokens and unknown cost status. The sessions query output was truncated, so only routing details are reliably captured.

## Facts
- gateway_routing schema: scope TEXT (pk), session_key TEXT (pk), entry_json TEXT, updated_at REAL
- Top routing row: scope=/Users/davec/.hermes/sessions, session_key=agent:main:telegram:dm:7451734548, session_id=20260813_141806_679d91d8
- Routing entry display_name=Dave Carlton, platform=telegram, chat_type=dm, metadata={}
- Token accounting: input/output/cache tokens 0, last_prompt_tokens=50561, estimated_cost_usd=0.0, cost_status=unknown
- Entry state: expiry_finalized=false, suspended=false, resume_pending=false, is_fresh_reset=false, was_auto_reset=false
- Entry timestamps: created_at=2026-08-13T14:18:06, updated_at=2026-08-14T06:49:48, updated_at epoch=1789113468.1065788
- Output was truncated; sessions query results not fully visible

## Concepts
- SQLite state inspection
- gateway routing
- session metadata

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
