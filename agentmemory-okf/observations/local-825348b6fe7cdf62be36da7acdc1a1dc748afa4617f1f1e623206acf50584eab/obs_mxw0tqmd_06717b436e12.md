---
type: FileRead
title: Read freefall catalog.py module
description: Live model catalogs (OpenRouter, Vercel) filtered to image+tool capable models
resource: agentmemory://observation/obs_mxw0tqmd_06717b436e12
tags: ["model catalog", "OpenRouter", "Vercel AI Gateway", "httpx", "dataclass", "fileread"]
timestamp: 2026-12-20T15:48:52.357671+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

Read the catalog module which fetches and filters public model lists from OpenRouter and Vercel AI Gateway, caching results for 24 hours. Models are parsed into a Model dataclass and filtered to those supporting image input and tool calling (drives_freefall). Output was truncated mid-file.

## Facts
- File: /Users/davec/Work/freefall/src/freefall/catalog.py
- CATALOG_VENDORS = ("openrouter", "vercel"); cache TTL 24h; HTTP timeout 15s; MAX_BYTES 16MB
- Model dataclass fields: id, name, vision, tools, context (default 0), tested (default False); drives_freefall() requires vision and tools
- Catalog dataclass: vendor, models, fetched_at (epoch), source; date property formats UTC; filtered() supports vision/tools flags
- _openrouter parser: requires "text" in output_modalities; vision if "image" in input_modalities; tools if "tools" in supported_parameters
- _vercel parser: requires type == "language" and "text" in output modalities
- Tested models loaded from tested_models.json beside this file; cache stored in profile data_dir/catalog/<vendor>.json
- Plain GET to config.base_url(vendor)+"/models" with dedicated httpx client (no default headers)

## Concepts
- model catalog
- OpenRouter
- Vercel AI Gateway
- httpx
- dataclass

## Files
- `/Users/davec/Work/freefall/src/freefall/catalog.py`

_Importance: 4 · Confidence: 1_
