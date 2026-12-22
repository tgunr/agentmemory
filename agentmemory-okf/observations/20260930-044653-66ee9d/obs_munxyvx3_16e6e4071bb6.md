---
type: CommandRun
title: grep cache paths in model_metadata.py
description: Searched /Users/davec/.hermes/hermes-agent/agent/model_metadata.py for cache path and JSON references
resource: agentmemory://observation/obs_munxyvx3_16e6e4071bb6
tags: ["disk cache", "TTL memoization", "JSON cache files", "model metadata caching", "atomic JSON writes", "commandrun"]
timestamp: 2026-09-30T10:07:37.237221+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

A grep command identified disk cache path definitions and JSON I/O patterns in model_metadata.py. Three cache files are managed via _cache_file(): local_endpoint_probes.json, openrouter_model_metadata.json, and endpoint_model_metadata.json, with TTL-based memoization and atomic writes for model/endpoint metadata caching.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/agent/model_metadata.py
- Line 186-187: _local_probe_disk_cache_path() returns _cache_file("local_endpoint_probes.json")
- Line 200-202: _get_model_metadata_cache_path() returns _cache_file("openrouter_model_metadata.json")
- Lines 208-227: model metadata cache uses stat().st_mtime for age, open("r", encoding="utf-8-sig"), and atomic_json_write with indent=0
- Line 232-234: _get_endpoint_metadata_cache_path() returns _cache_file("endpoint_model_metadata.json")
- Lines 241, 248: endpoint cache uses _ttl_memo_get/_ttl_memo_put with _ENDPOINT_MODEL_CACHE_TTL
- Lines 744-1000: Various JSON response parsing from HTTP responses (ollama, vllm, OpenRouter-style endpoints)
- Exit code 0, no errors

## Concepts
- disk cache
- TTL memoization
- JSON cache files
- model metadata caching
- atomic JSON writes

## Files
- `/Users/davec/.hermes/hermes-agent/agent/model_metadata.py`

_Importance: 5 · Confidence: 1_
