---
type: CommandRun
title: grep located KW_ONLY usages in agent dataclasses
description: Ran grep -rn "KW_ONLY" --include='*.py' from ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mugd997v_fb78e11e72e4
tags: ["Python dataclasses KW_ONLY", "keyword-only fields", "commandrun"]
timestamp: 2026-09-25T02:53:25.865248+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A recursive grep for KW_ONLY across Python files in ~/.hermes/hermes-agent returned matches in both project source and installed dependencies. The agent files agent/moa_loop.py and agent/pet/render.py import KW_ONLY from dataclasses and use a `_` field typed as KW_ONLY to mark keyword-only sections in dataclasses, consistent with Python 3.11's dataclasses module. This confirms the codebase relies on the dataclass kw_only marker pattern.

## Facts
- Exit code 0; matches found in project code and site-packages
- agent/moa_loop.py:19 imports KW_ONLY; line 169 declares _: KW_ONLY
- agent/pet/render.py:19 imports KW_ONLY; line 282 declares _: KW_ONLY
- Python 3.11 dataclasses.py defines KW_ONLY = _KW_ONLY_TYPE() at line 193
- Dependents annotated_types, mcp server/client, and _pytest also use KW_ONLY

## Concepts
- Python dataclasses KW_ONLY
- keyword-only fields

## Files
- `~/.hermes/hermes-agent/agent/moa_loop.py`
- `~/.hermes/hermes-agent/agent/pet/render.py`

_Importance: 4 · Confidence: 1_
