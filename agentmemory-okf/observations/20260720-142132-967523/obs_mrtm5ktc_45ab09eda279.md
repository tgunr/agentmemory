---
type: FileRead
title: Read viewer index.html lines 1240-1299 (API + routing helpers)
description: Single-page viewer app; auth prompt, REST api wrapper, tab routing
resource: agentmemory://observation/obs_mrtm5ktc_45ab09eda279
tags: ["viewer HTTP client", "Bearer token auth", "hash-based routing", "fileread"]
timestamp: 2026-07-20T19:24:24.093424+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 2
confidence: 1
---
# Summary

Inspected mid-section of the viewer's main HTML file. The code implements the viewer's HTTP layer (token-authenticated fetch to /agentmemory/*) and hash-based tab routing. No changes were made; this is a read-only observation.

## Facts
- File: /Volumes/AI/agentmemory/src/viewer/index.html (4210 lines total)
- Read offset 1240, limit 60 (lines 1240-1299)
- hideViewerAuthPrompt() removes 'open' class and clears innerHTML of #viewer-auth host
- api(path, opts) builds URL REST + '/agentmemory/' + path, attaches Cache-Control: no-cache, injects Bearer viewer token if present and no Authorization header
- api() returns null on non-ok (logs warning, shows auth prompt on 401) or fetch error
- apiGet/apiPost/apiDelete convenience wrappers; POST/DELETE set Content-Type application/json and stringify body
- normalizeTab(tab) strips leading #, lowercases, validates against TAB_IDS, defaults to 'dashboard'
- tabFromRoute() reads window.location.hash, decodesURIComponent, falls back to 'dashboard' on error

## Concepts
- viewer HTTP client
- Bearer token auth
- hash-based routing

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 2 · Confidence: 1_
