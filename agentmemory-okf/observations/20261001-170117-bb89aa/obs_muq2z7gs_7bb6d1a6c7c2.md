---
type: Error
title: web_extract failed: backend limitation
description: Attempted to extract content from Apple App Store URLs
resource: agentmemory://observation/obs_muq2z7gs_7bb6d1a6c7c2
tags: ["web scraping", "backend configuration", "API limitation", "error"]
timestamp: 2026-10-01T22:03:22.632576+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 3
confidence: 1
---
# Summary

The agent attempted to scrape information from three NFC-related App Store pages to gather competitive intelligence or feature sets. The operation failed because the active web extraction backend does not support full URL content extraction.

## Facts
- The tool web_extract failed to fetch content from the provided URLs.
- The error is due to the current backend (Brave Search Free) being restricted to search queries only.
- To perform extraction, the configuration must be updated to use firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web scraping
- backend configuration
- API limitation

_Importance: 3 · Confidence: 1_
