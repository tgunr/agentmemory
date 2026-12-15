---
type: Error
title: web_extract failed due to backend limitation
description: Attempted to extract content from Medium article
resource: agentmemory://observation/obs_mtomt4p6_2e0b91d24819
tags: ["web scraping", "backend configuration", "content extraction", "error"]
timestamp: 2026-09-05T17:03:16.743688+00:00
source: agentmemory
session_id: 20260905_120304_5a7a49
importance: 3
confidence: 1
---
# Summary

The attempt to scrape a Medium article failed because the current web extraction backend (Brave Search) is restricted to search queries. The tool requires a different backend configuration to perform full URL content extraction.

## Facts
- URL: https://githubdaily.medium.com/why-i-no-longer-use-oh-my-zsh-04f10fcc8615
- Brave Search (Free) backend only supports search, not content extraction
- Required backends for extraction: firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web scraping
- backend configuration
- content extraction

_Importance: 3 · Confidence: 1_
