---
type: Error
title: Web extraction failed due to backend limitation
description: Attempt to extract content from multibuild.io/dashboard
resource: agentmemory://observation/obs_mv2mfz87_a99f69ce961d
tags: ["web scraping", "backend configuration", "search engine limitations", "error"]
timestamp: 2026-10-10T16:41:31.904353+00:00
source: agentmemory
session_id: 20261010_113107_103528
importance: 3
confidence: 1
---
# Summary

The attempt to scrape the dashboard URL failed because the active search backend does not support full page extraction. The system requires a configuration change to a capable extraction backend to proceed with web scraping tasks.

## Facts
- The current web extraction backend is set to Brave Search (Free)
- Brave Search (Free) is restricted to search-only functionality and cannot perform URL content extraction
- Supported extraction backends include firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web scraping
- backend configuration
- search engine limitations

_Importance: 3 · Confidence: 1_
