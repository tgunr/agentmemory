---
type: CommandRun
title: Attempted to apply grok_bucket=ai-dev facet to memory; failed due to missing targetType
description: Terminal script queried local agentmemory API at localhost:3111 and POSTed a facet that was rejected
resource: agentmemory://observation/obs_mthlhx03_b2993fb80e14
tags: ["agentmemory API", "memory facets", "grok_bucket dimension", "targetType validation", "commandrun"]
timestamp: 2026-08-31T18:52:10.706058+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

A terminal script searched the local agentmemory API for the memory containing a specific target id and then tried to attach a grok_bucket facet of value ai-dev. The memory was found (mem_mthhnvlo_dce3a4839439) but the facet call was rejected because the required targetType field was missing, so the facet was not applied.

## Facts
- The script read AGENTMEMORY_SECRET from ~/.agentmemory/.env and used it as a Bearer token for http://localhost:3111/agentmemory APIs.
- It paginated /agentmemory/memories (limit 5000, offset loop) to locate a memory whose content contained target id 095e5e53-1a00-4402-ba75-7727e7d6ac9d.
- The matching memory id is mem_mthhnvlo_dce3a4839439.
- The facet POST to /agentmemory/facets with targetId=mem_mthhnvlo_dce3a4839439, dimension=grok_bucket, value=ai-dev failed with error "targetType must be one of: action, memory, observation" and success=False.
- The facet request omitted the required targetType field, so it must be retried with a valid value such as "memory".

## Concepts
- agentmemory API
- memory facets
- grok_bucket dimension
- targetType validation

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
