---
type: file_edit
title: Refactor facet calls in grok_tag.py to use helper function
description: Replace am_post API calls with facet() wrapper
resource: agentmemory://observation/obs_mthlj1wf_af98e8fd611f
tags: ["API refactoring", "facet helper function", "agent memory facets", "file_edit"]
timestamp: 2026-08-31T18:53:03.707872+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

The patch refactored direct Agent Memory API calls into a facet() helper function wrapper in grok_tag.py. This standardizes how grok_bucket and project facets are set on agent memory targets while preserving the existing try/except error handling and success/failure counters.

## Facts
- Replaced two am_post("/agentmemory/facets", ...) calls with facet() helper calls in /Users/davec/.hermes/scripts/grok_tag.py
- Dimensions affected: "grok_bucket" and "project"
- Lint status: ok, patch applied successfully
- Only the facet-setting logic changed; error handling (ok/fail counters, exception printing) unchanged

## Concepts
- API refactoring
- facet helper function
- agent memory facets

## Files
- `/Users/davec/.hermes/scripts/grok_tag.py`

_Importance: 5 · Confidence: 1_
