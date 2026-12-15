---
type: Error
title: Python KeyError in web_extract execution
description: Failed to process web extraction results due to configuration error
resource: agentmemory://observation/obs_mxj090gt_71bab5c62c2a
tags: ["web extraction", "KeyError", "backend configuration", "web.extract_backend", "error"]
timestamp: 2026-12-11T13:11:45.053060+00:00
source: agentmemory
session_id: local-255e2d8a5490eb0c1cb9802e7f6f30a223e40992dd021b94bb748186940e8eab
importance: 5
confidence: 1
---
# Summary

An attempt to extract content from multiple product URLs failed because the web_extract tool was using a search-only backend. This caused the returned object to lack the 'results' key, triggering a KeyError in the user's script.

## Facts
- The code failed with a KeyError: 'results' because the web_extract tool did not return the expected dictionary structure.
- The root cause is that the default Brave Search backend is search-only and cannot perform URL content extraction.
- To fix this, web.extract_backend must be set to firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web extraction
- KeyError
- backend configuration
- web.extract_backend

_Importance: 5 · Confidence: 1_
