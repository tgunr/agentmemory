---
type: Error
title: web_extract tool failed due to backend limitations
description: Attempted to extract content from multiple URLs using Brave Search
resource: agentmemory://observation/obs_mxosvv0j_cff160029e5b
tags: ["web scraping", "backend configuration", "content extraction", "error"]
timestamp: 2026-12-15T14:32:11.203216+00:00
source: agentmemory
session_id: local-7350fd1bc93ff9856d8553a6c895bcf6b4015adaa64d734c627bccf96965f47d
importance: 4
confidence: 1
---
# Summary

The web_extract tool failed because the current search backend (Brave Search Free) lacks content extraction capabilities. A configuration change to the extract_backend is required to proceed with web scraping tasks.

## Facts
- Brave Search (Free) is a search-only backend and does not support URL content extraction.
- To enable extraction, web.extract_backend must be set to firecrawl, tavily, keenable, exa, or parallel.
- Attempted URLs: https://carltoncrafted.com/, https://carltoncrafted.com/pages/contact.php, https://carltoncrafted.com/designs/, https://carltoncrafted.com/signs/signs.html

## Concepts
- web scraping
- backend configuration
- content extraction

_Importance: 4 · Confidence: 1_
