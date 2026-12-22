---
type: Error
title: web_extract failed: Brave Search backend cannot extract URL content
description: Attempted to extract 3 CFR Title 38 URLs with search-only backend
resource: agentmemory://observation/obs_mw90zbq5_43dfebf52aac
tags: ["web content extraction", "backend configuration", "CFR Title 38", "web.extract_backend", "error"]
timestamp: 2026-11-09T08:54:48.603168+00:00
source: agentmemory
session_id: local-dea590cd4dd46651e8c68ac043e0db21e5690339106236d9f290001a269d363f
importance: 3
confidence: 1
---
# Summary

The web_extract tool failed because the configured Brave Search (Free) backend only supports search queries and cannot fetch or extract content from URLs. The user attempted to retrieve three Title 38 CFR regulation pages from Cornell Law and eCFR. A content extraction backend such as firecrawl, tavily, keenable, exa, or parallel must be configured instead.

## Facts
- web_extract was called with 3 URLs: law.cornell.edu/cfr/text/38/3.343, ecfr.gov section 4.16, and law.cornell.edu/cfr/text/38/3.951
- Error returned: Brave Search (Free) is search-only and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, or parallel via web.extract_backend setting

## Concepts
- web content extraction
- backend configuration
- CFR Title 38
- web.extract_backend

## Files
- `https://www.law.cornell.edu/cfr/text/38/3.343`
- `https://www.ecfr.gov/current/title-38/chapter-I/part-4/subpart-A/subject-group-ECFR0aab5b0e4b9c2e7/section-4.16`
- `https://www.law.cornell.edu/cfr/text/38/3.951`

_Importance: 3 · Confidence: 1_
