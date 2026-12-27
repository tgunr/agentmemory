---
type: file_edit
title: Add BASE path constant to index.html for reverse proxy
description: apple-all-deploy/index.html served under /apple-all/
resource: agentmemory://observation/obs_mtr4za87_4aaced7cb578
tags: ["reverse proxy path prefix", "client-side base URL detection", "file_edit"]
timestamp: 2026-09-07T11:07:29.241276+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

Patched the deployed index.html to compute a BASE path from the script's own URL, defaulting to '/apple-all'. This lets client-side code prefix API requests correctly when served behind the Apache reverse proxy.

## Facts
- File edited: /private/tmp/apple-all-deploy/index.html
- Added BASE constant derived from document.currentScript src pathname, falling back to '/apple-all'
- BASE strips trailing /index.html and trailing slash
- Intended for prefixing API paths under Apache reverse proxy

## Concepts
- reverse proxy path prefix
- client-side base URL detection

## Files
- `/private/tmp/apple-all-deploy/index.html`

_Importance: 5 · Confidence: 1_
