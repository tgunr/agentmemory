---
type: CommandRun
title: Grep finds skill_bundles reference in api/commands.py
description: Searched hermes-webui Python files for build_bundle_invocation or skill_bundles, excluding cache and tests
resource: agentmemory://observation/obs_mrxddr93_aec784e5dfb2
tags: ["grep file search", "skill_bundles", "build_bundle_invocation", "commandrun"]
timestamp: 2026-07-23T10:29:53.845309+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 4
confidence: 1
---
# Summary

A terminal grep command searched for references to "build_bundle_invocation" or "skill_bundles" across Python files in the hermes-webui project, excluding __pycache__ and tests directories. The only match was /Users/davec/hermes-webui/api/commands.py, indicating this file contains bundle invocation or skill bundle logic.

## Facts
- Command: grep -rln "build_bundle_invocation\|skill_bundles" /Users/davec/hermes-webui --include="*.py" 2>/dev/null | grep -v __pycache__ | grep -v tests | head -10
- Match found in /Users/davec/hermes-webui/api/commands.py
- Exit code 0, no errors

## Concepts
- grep file search
- skill_bundles
- build_bundle_invocation

## Files
- `/Users/davec/hermes-webui/api/commands.py`

_Importance: 4 · Confidence: 1_
