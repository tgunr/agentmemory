---
type: file_edit
title: Add kilo provider to config base URLs
description: Inserted kilo entry in provider URL mapping
resource: agentmemory://observation/obs_mxw0xk3a_7a6dbb4706a4
tags: ["provider configuration", "base URL mapping", "AI gateway", "file_edit"]
timestamp: 2026-12-20T15:51:50.518048+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A new "kilo" provider was registered in the provider base URL mapping in config.py, pointing at https://api.kilo.ai/api/gateway. This expands supported AI gateway providers so the app can route requests to Kilo's gateway alongside existing providers like vercel and ollama.

## Facts
- File modified: /Users/davec/Work/freefall/src/freefall/config.py
- Added "kilo": "https://api.kilo.ai/api/gateway" to provider base URL dict
- Entry placed between "vercel" and "ollama" entries
- Lint status ok, patch applied successfully

## Concepts
- provider configuration
- base URL mapping
- AI gateway

## Files
- `/Users/davec/Work/freefall/src/freefall/config.py`

_Importance: 5 · Confidence: 1_
