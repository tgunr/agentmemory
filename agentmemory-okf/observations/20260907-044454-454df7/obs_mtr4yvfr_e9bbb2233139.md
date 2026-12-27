---
type: file_edit
title: Normalize request paths under APP_BASE in server.js
description: Node HTTP server now strips the reverse-proxy base path before routing
resource: agentmemory://observation/obs_mtr4yvfr_e9bbb2233139
tags: ["reverse proxy path normalization", "Node.js HTTP server routing", "file_edit"]
timestamp: 2026-09-07T11:07:10.110080+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

The HTTP request router was updated to account for Apache reverse-proxying under /apple-all. It now strips the APP_BASE prefix, rejects unrelated paths, normalizes trailing slashes, and serves the same index.html for /apple-all.html.

## Facts
- Modified /private/tmp/apple-all-deploy/server.js
- Request pathname is now normalized from rawPath relative to APP_BASE
- Paths outside APP_BASE return 404 with { error: 'Not found' }
- Trailing slashes are removed from normalized paths longer than one character
- Static index.html is also served for /apple-all.html
- Lint status is ok

## Concepts
- reverse proxy path normalization
- Node.js HTTP server routing

## Files
- `/private/tmp/apple-all-deploy/server.js`

_Importance: 5 · Confidence: 1_
