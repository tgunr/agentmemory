---
type: file_edit
title: Claude export completed; plan updated with schema + adapter details
description: session-consolidation-plan.md marks Claude source as DONE (2026-09-01)
resource: agentmemory://observation/obs_mti60kac_d7e98b92416f
tags: ["OKF bundle", "session consolidation", "conversation export schema", "adapter script", "idempotent import", "telemetry exclusion", "AM indexing", "file_edit"]
timestamp: 2026-09-01T04:26:33.011124+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 6
confidence: 1
---
# Summary

Replaced the "Claude — unknown paths/schema" placeholder in the session consolidation plan with verified completion details. The export schema was mapped (flat 285-conv list, pre-ordered chat_messages, flattened text vs. content blocks), and a dedicated adapter script now produces 282 conversation + 11 project markdown files in the OKF bundle for AM indexing. The telemetry metadata folder was deliberately excluded, and the lack of project linkage on conversations is noted as a known gap shared with Grok.

## Facts
- Claude export verified as 3 one-time download zips containing: conversations.json, projects/*.json, and light_metadata-000/
- conversations.json is a FLAT LIST of 285 conversations — not nested
- chat_messages array is already in thread order — must NOT be sorted
- `text` field holds flattened text; `content` blocks carry tool_use/tool_result/thinking
- projects/*.json: 11 shells, only 2 contain real docs
- light_metadata-000/ (users + login history) skipped as telemetry
- Adapter script: ~/.hermes/scripts/claude_to_okf.py — takes directory input, idempotent, supports --dry-run, has import manifest guard
- Output: 282 conversations + 11 projects converted to claude__*.md in the OKF bundle, then indexed into AM
- Conversations have no project linkage (same limitation as Grok)

## Concepts
- OKF bundle
- session consolidation
- conversation export schema
- adapter script
- idempotent import
- telemetry exclusion
- AM indexing

## Files
- `/Users/davec/.hermes/plans/session-consolidation-plan.md`
- `~/.hermes/scripts/claude_to_okf.py`

_Importance: 6 · Confidence: 1_
