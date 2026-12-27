---
type: CommandRun
title: grok-verify.py executed, crashed on manifest KeyError
description: Ran python3 /tmp/grok-verify.py to verify grok memory system state
resource: agentmemory://observation/obs_mthm25r5_85af17ce2f58
tags: ["grok memory facets verification", "OKF bundle", "manifest parsing", "KeyError", "commandrun"]
timestamp: 2026-08-31T19:07:55.167054+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

The verification script /tmp/grok-verify.py ran six checks against a grok-based memory/knowledge system. The first five sections completed, revealing an empty facets query, a 404 on a known memory facet-get, 121 untagged grok docs in the OKF bundle, three project knowledge directories each with an INDEX.md, and an archive with 95 docs and 89 assets. The final manifest section crashed with a KeyError on 'imports', indicating the manifest structure does not contain an 'imports' key as expected.

## Facts
- Command: python3 /tmp/grok-verify.py
- Section 1: AM facets query by grok_bucket returned raw results [], success true
- Section 2: AM facet-get on known grok memory returned memory None, facets error HTTP 404 Not Found
- Section 3: OKF bundle contains 121 grok docs, 0 tagged, buckets empty
- Section 4: Project knowledge dirs - leveler 9 docs, carltoncrafted 5 docs, cooking/recipes 12 docs, all with INDEX.md=yes
- Section 5: Archive has 95 archived docs, 89 assets, README True, csv True
- Section 6 (Manifest): crashed with KeyError: 'imports' at line 68, i = m3["imports"][0]
- Exit code was 0 despite the KeyError traceback

## Concepts
- grok memory facets verification
- OKF bundle
- manifest parsing
- KeyError

## Files
- `/tmp/grok-verify.py`

_Importance: 4 · Confidence: 1_
