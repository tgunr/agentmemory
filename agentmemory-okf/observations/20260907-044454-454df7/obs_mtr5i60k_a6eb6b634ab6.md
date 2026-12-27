---
type: file_edit
title: Prefix add-all API path with BASE variable
description: index.html fetch call updated for deployment base URL
resource: agentmemory://observation/obs_mtr5i60k_a6eb6b634ab6
tags: ["base URL handling", "fetch API", "deployment configuration", "file_edit"]
timestamp: 2026-09-07T11:22:10.283725+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 4
confidence: 1
---
# Summary

A fetch call in index.html was updated to prefix the API endpoint with a BASE variable, ensuring the add-all request resolves correctly relative to the app's base URL during deployment. This aligns the endpoint with other API calls that already use BASE.

## Facts
- File edited: /tmp/apple-all-deploy/index.html
- Changed fetch URL from '/api/add-all' to 'BASE + '/api/add-all''
- Patch applied successfully; no linter for .html files

## Concepts
- base URL handling
- fetch API
- deployment configuration

## Files
- `/tmp/apple-all-deploy/index.html`

_Importance: 4 · Confidence: 1_
