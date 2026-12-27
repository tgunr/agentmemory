---
type: Error
title: web_extract failed: Brave Search backend cannot extract URL content
description: TDCJ offender search for James West
resource: agentmemory://observation/obs_mudtb9ik_a738feef57c1
tags: ["web scraping", "URL extraction", "Brave Search backend configuration", "error"]
timestamp: 2026-09-23T07:59:34.889131+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

The web_extract tool attempted to extract content from a TDCJ offender search page for James West but failed because the configured backend (Brave Search Free) is search-only and does not support URL content extraction. The error response recommends switching to firecrawl, tavily, keenable, exa, or parallel to enable full page extraction.

## Facts
- Tool: web_extract
- Backend: Brave Search (Free)
- Error: search-only backend cannot extract URL content
- Target URL: https://offender.tdcj.texas.gov/OffenderSearch/offenderSearchAction.do?lastName=West&firstName=James&gender=M&searchType=On
- Suggested backends: firecrawl, tavily, keenable, exa, parallel
- Timestamp: 2026-09-23T07:59:34.889131+00:00

## Concepts
- web scraping
- URL extraction
- Brave Search backend configuration

## Files
- `https://offender.tdcj.texas.gov/OffenderSearch/offenderSearchAction.do?lastName=West&firstName=James&gender=M&searchType=On`

_Importance: 3 · Confidence: 1_
