---
type: file_edit
title: Patch llama_proxy.py header filtering to use HOP_BY_HOP list
description: skill_manage post_tool_call hook
resource: agentmemory://observation/obs_mtk9ue64_1f846d78e99f
tags: ["HTTP hop-by-hop headers", "proxy header filtering", "file_edit"]
timestamp: 2026-09-02T15:49:15.956221+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

The skill_manage tool patched scripts/llama_proxy.py to replace a simple header filter that only excluded the "host" header with a more comprehensive filter using the HOP_BY_HOP constant. This improves HTTP proxy correctness by stripping all hop-by-hop headers rather than just host.

## Facts
- Patched scripts/llama_proxy.py via skill_manage with action "patch"
- Changed header exclusion from only "host" header to all headers in HOP_BY_HOP constant
- Operation name: local-llm-hermes-serving
- 1 operation applied successfully
- Old string: headers = {k: v for k, v in request.headers.items() if k.lower() != "host"}
- New string: headers = {k: v for k, v in request.headers.items() if k.lower() not in HOP_BY_HOP}

## Concepts
- HTTP hop-by-hop headers
- proxy header filtering

## Files
- `scripts/llama_proxy.py`

_Importance: 4 · Confidence: 1_
