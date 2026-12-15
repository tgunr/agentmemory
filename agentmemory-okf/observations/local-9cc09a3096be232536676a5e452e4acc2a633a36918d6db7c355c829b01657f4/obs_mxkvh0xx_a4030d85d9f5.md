---
type: Error
title: web_extract tool failure
description: Attempted to extract content from atomm.com using Brave Search backend
resource: agentmemory://observation/obs_mxkvh0xx_a4030d85d9f5
tags: ["web scraping backend", "tool configuration", "web_extract", "error"]
timestamp: 2026-12-12T20:33:33.189567+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

The web_extract tool failed because the currently configured Brave Search backend does not support content scraping. To resolve this, the extraction backend configuration must be updated to a supported service like firecrawl or tavily.

## Facts
- Brave Search (Free) is limited to search functionality and cannot perform URL content extraction.
- The tool requires switching web.extract_backend to firecrawl, tavily, keenable, exa, or parallel for extraction tasks.
- Target URL: https://www.atomm.com/laser-projects

## Concepts
- web scraping backend
- tool configuration
- web_extract

_Importance: 4 · Confidence: 1_
