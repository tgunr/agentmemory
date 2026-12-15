---
type: Error
title: web_extract failed: backend limitation
description: Attempted to fetch config.json from Hugging Face
resource: agentmemory://observation/obs_mt7b1azi_edbddf72fef1
tags: ["web scraping backend", "URL extraction", "error"]
timestamp: 2026-08-24T14:01:37.740575+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 3
confidence: 1
---
# Summary

The attempt to read a remote JSON configuration file failed because the active web extraction backend does not support URL content scraping. This prevents the agent from inspecting the model configuration for Qwen3-14B.

## Facts
- The tool web_extract failed to retrieve content from https://huggingface.co/Qwen/Qwen3-14B/raw/main/config.json
- Current backend Brave Search (Free) is restricted to search-only operations
- Successful extraction requires switching web.extract_backend to firecrawl, tavily, exa, or parallel

## Concepts
- web scraping backend
- URL extraction

## Files
- `https://huggingface.co/Qwen/Qwen3-14B/raw/main/config.json`

_Importance: 3 · Confidence: 1_
