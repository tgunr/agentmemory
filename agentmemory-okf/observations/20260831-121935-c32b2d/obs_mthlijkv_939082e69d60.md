---
type: file_edit
title: Add API error validation and facet helper to grok_tag.py
description: Patched /Users/davec/.hermes/scripts/grok_tag.py
resource: agentmemory://observation/obs_mthlijkv_939082e69d60
tags: ["Python urllib.request", "HTTP POST JSON API", "error handling", "agent memory API", "file_edit"]
timestamp: 2026-08-31T18:52:39.964024+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

The patch improves am_post by surfacing API failures as exceptions instead of returning silent error payloads. It also adds a reusable facet helper for creating memory facets through the agent memory API.

## Facts
- Modified /Users/davec/.hermes/scripts/grok_tag.py to check parsed JSON response in am_post.
- If response is a dict with success equal to False, am_post raises RuntimeError using d.get("error", str(d)).
- Added facet(mid, dim, val, secret) helper posting to /agentmemory/facets with targetId mid, targetType memory, dimension dim, and value val.
- Patch retained existing POST behavior: urllib.request.Request to AM_URL plus path, JSON body, Bearer Authorization, Content-Type application/json, and timeout=30.
- Patch applied successfully and lint status was ok.

## Concepts
- Python urllib.request
- HTTP POST JSON API
- error handling
- agent memory API

## Files
- `/Users/davec/.hermes/scripts/grok_tag.py`

_Importance: 4 · Confidence: 1_
