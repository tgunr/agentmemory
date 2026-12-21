---
type: Error
title: click refused: bare element_index requires snapshot_id or element_token
description: computer_use click with element 199 rejected by schema validation
resource: agentmemory://observation/obs_mt31nh3j_3e32a6221ba7
tags: ["computer_use tool", "element_token", "snapshot_id", "tool schema validation", "refused action / escalation", "error"]
timestamp: 2026-08-21T14:27:51.244847+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 3
confidence: 1
---
# Summary

A computer_use click failed because the tool's contract requires element references to be anchored: either pass an element_token, or pass snapshot_id alongside element_index. The bare index 199 was refused with snapshot_id_required and escalated, so the next attempt must include one of those identifiers.

## Facts
- Action was click with element index 199 (no snapshot_id, no element_token).
- Error message: "click: bare element_index is not accepted; pass element_token, or snapshot_id together with element_index".
- Refusal code: snapshot_id_required; status: refused.
- Verdict decision: escalate.
- Fix: re-issue the click with an element_token, or with snapshot_id plus element_index.

## Concepts
- computer_use tool
- element_token
- snapshot_id
- tool schema validation
- refused action / escalation

_Importance: 3 · Confidence: 1_
