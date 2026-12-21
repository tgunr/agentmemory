---
type: Error
title: session_search failed: around_message_id 1 not in session
description: Tool call toolu_vrtx_01FVnkjBNs17tNEaDXMdZggL returned a not-found error for message id 1 in session local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
resource: agentmemory://observation/obs_mwxjuhjs_fa3dcc6b0f8a
tags: ["session_search", "message retrieval by anchor id", "session history window", "error"]
timestamp: 2026-11-26T12:49:23.800533+00:00
source: agentmemory
session_id: local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491
importance: 2
confidence: 1
---
# Summary

A session_search call was issued to retrieve messages around id 1 in a specific session, but the referenced message does not exist in that session's history, so the lookup failed. This suggests the requested anchor message id is stale or belongs to a different session.

## Facts
- Tool name was session_search with parameters around_message_id=1, window=20, role_filter=user,assistant.
- Error: "around_message_id 1 not in session_id local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d".
- Response success=false; tool status was error with duration_ms=2.
- Associated task_id local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491 and turn_id local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491:local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491:108ca2e0.

## Concepts
- session_search
- message retrieval by anchor id
- session history window

_Importance: 2 · Confidence: 1_
