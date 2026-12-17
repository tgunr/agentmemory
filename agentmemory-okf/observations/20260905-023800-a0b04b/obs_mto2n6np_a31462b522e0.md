---
type: Error
title: Web extraction failed
description: Attempted to extract content from GitHub documentation URL
resource: agentmemory://observation/obs_mto2n6np_a31462b522e0
tags: ["web scraping configuration", "backend integration", "error"]
timestamp: 2026-09-05T07:38:47.026547+00:00
source: agentmemory
session_id: 20260905_023800_a0b04b
importance: 3
confidence: 1
---
# Summary

The attempt to read the auto-model-tiers documentation failed because the current web extraction backend is restricted to search results only. The agent needs to reconfigure the extraction backend to a supported service to access specific URL content.

## Facts
- URL: https://github.com/Kilo-Org/kilocode/blob/main/packages/kilo-docs/pages/contributing/architecture/auto-model-tiers.md
- Error: Brave Search (Free) backend is search-only and cannot perform URL extraction
- Suggested fix: Set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web scraping configuration
- backend integration

## Files
- `packages/kilo-docs/pages/contributing/architecture/auto-model-tiers.md`

_Importance: 3 · Confidence: 1_
