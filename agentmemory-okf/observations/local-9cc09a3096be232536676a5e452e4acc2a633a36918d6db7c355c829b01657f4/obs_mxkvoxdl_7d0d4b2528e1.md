---
type: Search
title: Found search API endpoints and parameters in DPoPcDB6.js
description: Searched /tmp/atomm/*.js for allpage/search, fit_mymachine, machineCodes
resource: agentmemory://observation/obs_mxkvoxdl_7d0d4b2528e1
tags: ["API endpoint discovery", "search parameters", "JavaScript minified code analysis", "search"]
timestamp: 2026-12-12T20:39:41.817224+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

A terminal Python script searched all .js files in /tmp/atomm for three needles related to search functionality. All three were found in DPoPcDB6.js: allpage/search endpoints for community search APIs, fit_mymachine as a GA4 analytics parameter, and machineCodes as part of search request filtering state. This reveals the search API surface and tracking parameters used in the frontend.

## Facts
- File DPoPcDB6.js contains /community/v2/web/allpage/search and /community/v1/studio/allpage/search endpoint definitions at offset 587677
- fit_mymachine appears as a GA4 event parameter in search panel click tracking at offset 112325
- machineCodes is a field in materialsSearch object within search request state at offset 598944
- Search command ran in /tmp/atomm with exit code 0, duration 208ms

## Concepts
- API endpoint discovery
- search parameters
- JavaScript minified code analysis

## Files
- `/tmp/atomm/DPoPcDB6.js`

_Importance: 5 · Confidence: 1_
