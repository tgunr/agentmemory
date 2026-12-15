---
type: Error
title: Web extraction failed
description: Attempted to extract content from qwenlm blog
resource: agentmemory://observation/obs_mt7b1azh_e29aefb2daa9
tags: ["web scraping backend", "tool configuration", "error"]
timestamp: 2026-08-24T14:01:37.740505+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 3
confidence: 1
---
# Summary

An attempt to fetch content from the Qwen3 blog via web_extract failed due to backend limitations. The current configuration uses a search-only backend that cannot parse full URL content.

## Facts
- The web_extract tool failed because the current backend is Brave Search (Free)
- Brave Search (Free) is limited to search results only and lacks URL extraction capabilities
- Required fix: Set web.extract_backend to firecrawl, tavily, exa, or parallel

## Concepts
- web scraping backend
- tool configuration

_Importance: 3 · Confidence: 1_
