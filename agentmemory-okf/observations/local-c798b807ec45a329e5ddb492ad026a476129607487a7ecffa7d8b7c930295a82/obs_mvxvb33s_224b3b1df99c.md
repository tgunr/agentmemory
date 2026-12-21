---
type: file_write
title: Wrote session lineage adoption verification script
description: /tmp/hermes-verify-move.py
resource: agentmemory://observation/obs_mvxvb33s_224b3b1df99c
tags: ["session lineage adoption", "profile migration", "Hermes state registry", "estado de sesión Hermes", "file_write"]
timestamp: 2026-11-01T13:30:31.666804+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 5
confidence: 1
---
# Summary

A Python verification script was written to test native profile move behavior: adopting a session lineage from a donor Hermes profile into a target profile with donor retirement. The script diagnostics session existence, adoption results, and post-move state for both databases.

## Facts
- Wrote /tmp/hermes-verify-move.py (1109 bytes, resolved to /private/tmp/hermes-verify-move.py)
- Script tests adopting session lineage SID=20261030_140842_13e155 from donor profile systems/state.db to target cc/state.db
- Uses hermes_state_registry.acquire and dst.adopt_session_lineage_from(src, SID, retire_donor=True)
- Lint status ok, dirs_created=true, verified=true
- Prints donor/target session state before and after adoption, including message counts and archived status

## Concepts
- session lineage adoption
- profile migration
- Hermes state registry
- estado de sesión Hermes

## Files
- `/tmp/hermes-verify-move.py`

_Importance: 5 · Confidence: 1_
