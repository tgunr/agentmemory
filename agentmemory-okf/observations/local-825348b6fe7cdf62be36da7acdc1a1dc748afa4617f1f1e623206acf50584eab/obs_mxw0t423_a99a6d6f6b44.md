---
type: Search
title: Search for "openrouter"/"vercel" vendor references across codebase
description: Mapped all non-provider call sites referencing the two routing vendors
resource: agentmemory://observation/obs_mxw0t423_a99a6d6f6b44
tags: ["vendor enumeration", "routing vendors", "hardcoded vendor strings", "search"]
timestamp: 2026-12-20T15:48:23.115756+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A grep across src/freefall (excluding provider modules) revealed that "openrouter" and "vercel" are hardcoded as routing vendors in at least 8 files: catalog, config, cli, server dispatch, decide/jev, providers __init__, and first_model. This indicates vendor identity is scattered rather than centralized, which matters for any effort to add or rename vendors.

## Facts
- catalog.py defines CATALOG_VENDORS = ("openrouter", "vercel") and PARSERS dict for both
- config.py: API key env vars OPENROUTER_API_KEY and AI_GATEWAY_API_KEY; base URLs; ROUTING_VENDORS frozenset
- cli.py: vendor choices in --provider arg; default model strings; env var mappings
- server/dispatch.py: display names "OpenRouter" and "Vercel AI Gateway"
- decide/jev.py: uses openrouter api_key and base_url
- providers/__init__.py: maps both vendor names
- first_model.py: references openrouter model

## Concepts
- vendor enumeration
- routing vendors
- hardcoded vendor strings

## Files
- `src/freefall/catalog.py`
- `src/freefall/config.py`
- `src/freefall/cli.py`
- `src/freefall/server/dispatch.py`
- `src/freefall/decide/jev.py`
- `src/freefall/providers/__init__.py`
- `src/freefall/first_model.py`

_Importance: 4 · Confidence: 1_
