---
type: Error
title: Profile storage rejected due to prohibited raw message body
description: Tool "pa" post_tool_call hook failed with ValueError on unsupported profile fields
resource: agentmemory://observation/obs_mxvrtekq_8085c2c5571b
tags: ["profile preferences", "user memory storage", "structured profile fields", "error"]
timestamp: 2026-12-20T11:36:40.201668+00:00
source: agentmemory
session_id: local-a9e2755aa6360854bddc1f2c93c3ed71b1ca0f50c9fea746786ff39ffa72cc20
importance: 4
confidence: 1
---
# Summary

The profile tool rejected a preference storage request because it contained raw message body text, which is prohibited in profile fields. The user attempted to store their name (TG), quiet hours, timezone, and business goals around CNC woodworking and related fabrication. Only structured profile fields are accepted; free-text memories must be handled differently.

## Facts
- Tool "pa" execution failed: ValueError - unsupported profile fields (raw message bodies and credentials are prohibited)
- Attempted action: remember, identity: owner, kind: preference, source: said, operation: profile
- User text included name "TG", quiet hours 17:00-midnight, timezone CST (UTC-06:00)
- Primary goal: family small business focused on CNC woodworking, laser cutting/etching, 3D printing, and epoxy inlays

## Concepts
- profile preferences
- user memory storage
- structured profile fields

_Importance: 4 · Confidence: 1_
