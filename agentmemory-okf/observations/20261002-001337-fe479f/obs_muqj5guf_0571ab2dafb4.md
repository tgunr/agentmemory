---
type: CommandRun
title: Traced write_tag_sidecar and merge_sidecar usage across codebase
description: grep over imgtagplus app/server/tags modules to understand sidecar persistence flow
resource: agentmemory://observation/obs_muqj5guf_0571ab2dafb4
tags: ["sidecar file persistence", "derived_tags", "merge_sidecar", "commandrun"]
timestamp: 2026-10-02T05:36:08.581250+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Ran grep commands to locate usages of write_tag_sidecar and derived_tags across app.py, server.py, and scanner.py, plus the merge_sidecar definition in tags.py. Confirmed sidecar persistence and merge logic live in these modules, with merge_sidecar adapting on-disk sidecar keys into merge_tags and returning a stable {"axes"} shape. This maps out the tag feedback/write path for future changes.

## Facts
- Command run: grep -rn 'write_tag_sidecar\|derived_tags' imgtagplus/app.py imgtagplus/scanner.py imgtagplus/server.py | head -20; echo ---MERGE---; grep -n 'def merge_sidecar' -A 25 imgtagplus/tags.py | head -30
- Workdir: /Users/davec/Desktop/DXF/imgtagplus-fork
- write_tag_sidecar imported in app.py line 29 and server.py line 34
- derived_tags referenced in app.py lines 50, 66, 85; server.py lines 354, 378
- write_tag_sidecar called at app.py:85 and server.py:376
- merge_sidecar defined at tags.py:515; wraps merge_tags and returns {"axes": ...}
- merge_sidecar extracts derived_tags, user_tags, user_overrides, user_deletions from sidecar Mapping
- Exit code 0, no error

## Concepts
- sidecar file persistence
- derived_tags
- merge_sidecar

## Files
- `imgtagplus/app.py`
- `imgtagplus/server.py`
- `imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
