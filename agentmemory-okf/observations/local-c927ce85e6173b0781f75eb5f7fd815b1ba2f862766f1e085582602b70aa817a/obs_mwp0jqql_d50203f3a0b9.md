---
type: Error
title: Web extraction failed due to backend limitation
description: Attempted to extract content from Texas legislative and SOS websites
resource: agentmemory://observation/obs_mwp0jqql_d50203f3a0b9
tags: ["web scraping configuration", "backend selection", "API limitations", "error"]
timestamp: 2026-11-20T13:27:00.374455+00:00
source: agentmemory
session_id: local-c927ce85e6173b0781f75eb5f7fd815b1ba2f862766f1e085582602b70aa817a
importance: 4
confidence: 1
---
# Summary

The attempt to fetch and extract content from specific Texas state websites failed because the active web backend (Brave Search) does not support content extraction. The agent needs to reconfigure the extraction backend to a supported service to proceed with data gathering.

## Facts
- Target URLs: https://tcss.legis.texas.gov/resources/BC/htm/BC.71.htm and https://www.sos.state.tx.us/corp/namefilingsfaqs.shtml
- Current tool configuration uses Brave Search (Free) which is restricted to search-only operations
- Error message indicates a requirement to change web.extract_backend to firecrawl, tavily, keenable, exa, or parallel for URL extraction

## Concepts
- web scraping configuration
- backend selection
- API limitations

_Importance: 4 · Confidence: 1_
