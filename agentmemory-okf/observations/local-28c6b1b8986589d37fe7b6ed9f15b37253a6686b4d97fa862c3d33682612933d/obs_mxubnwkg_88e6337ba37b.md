---
type: Observation
title: post_tool_call
description: 
resource: agentmemory://observation/obs_mxubnwkg_88e6337ba37b
tags: ["observation"]
timestamp: 2026-12-19T11:16:43.552470+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 0.3
---
# Summary

{"duration_ms":404,"error_message":null,"is_error":false,"status":"ok","task_id":"6e4e76fb-812b-40d9-81bf-159287c396ea","tool_call_id":"call_727f582c0350684ae88dce14","tool_input":{"new_string":"### 6.2 Rules\n\n1. **At most one automatic retry**, only for `429`/`503`, honoring `Retry-After`, reusing the same `Idempotency-Key`.\n2. **Never retry a timeout** on `send`/`ask` without the idempotency…

_Importance: 5 · Confidence: 0.3_
