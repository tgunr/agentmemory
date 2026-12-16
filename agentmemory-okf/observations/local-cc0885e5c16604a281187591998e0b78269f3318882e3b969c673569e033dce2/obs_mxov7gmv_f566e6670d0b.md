---
type: Error
title: web_extract failure due to backend limitations
description: Brave Search (Free) cannot extract URL content
resource: agentmemory://observation/obs_mxov7gmv_f566e6670d0b
tags: ["web extraction", "backend configuration", "web.extract_backend", "error"]
timestamp: 2026-12-15T15:37:11.671646+00:00
source: agentmemory
session_id: local-cc0885e5c16604a281187591998e0b78269f3318882e3b969c673569e033dce2
importance: 5
confidence: 1
---
# Summary

The agent attempted to extract text from specific news URLs using web_extract, but the current Brave Search backend does not support content extraction. To resolve this, the extraction backend configuration must be updated to a supported service.

## Facts
- The tool web_extract failed when attempting to process two Patch.com URLs.
- Brave Search (Free) is a search-only backend and lacks content extraction capabilities.
- Required configuration change: set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web extraction
- backend configuration
- web.extract_backend

_Importance: 5 · Confidence: 1_
