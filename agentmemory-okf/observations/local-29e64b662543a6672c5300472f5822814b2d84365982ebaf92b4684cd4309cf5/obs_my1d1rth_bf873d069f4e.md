---
type: file_edit
title: Added OOM pitfall to kilo-agentmemory-integration skill
description: skill_manage patch applied to skill kilo-agentmemory-integration
resource: agentmemory://observation/obs_my1d1rth_bf873d069f4e
tags: ["agentmemory pagination", "OOM heap limit exit 134", "kilo-agentmemory-integration", "file_edit"]
timestamp: 2026-12-24T09:29:53.429390+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 4
confidence: 1
---
# Summary

A patch was applied to the kilo-agentmemory-integration skill documenting an OOM failure where am_to_basic_memory.py fetched all ~11k AgentMemory sessions in one unpaginated request, exhausting the ~4.2GB heap and crashing the worker with exit status 134. The fix is to paginate with limit=500 and cursor parameters, and to check the worker log at the compose-state path rather than the compose supervisor log.

## Facts
- skill_manage applied 1 patch operation to skill "kilo-agentmemory-integration"; result success=true
- Added pitfall: unpaginated GET /agentmemory/sessions OOM-kills the AM node worker with FATAL ERROR heap limit, exit status 134
- am_to_basic_memory.py nightly step 3 fetched all sessions + summaries in one GET; ~11k sessions hit ~4.2GB heap limit, request hung 100s+, returned 500 invocation_stopped
- Fix: paginate with ?limit=500 + &cursor=, URL-quote cursor; nextCursor is base64 of {"key":startedAt,"id":sessionId}
- 500 sessions ~17s / 0.8MB; 22 pages covers 10.9k sessions with no heap growth
- Verify crash in /home/davec/data/agentmemory/compose-state/compose-*/agentmemory-3111/logs/agentmemory.log, not ~/.agentmemory/compose-3111.log

## Concepts
- agentmemory pagination
- OOM heap limit exit 134
- kilo-agentmemory-integration

## Files
- `kilo-agentmemory-integration`

_Importance: 4 · Confidence: 1_
