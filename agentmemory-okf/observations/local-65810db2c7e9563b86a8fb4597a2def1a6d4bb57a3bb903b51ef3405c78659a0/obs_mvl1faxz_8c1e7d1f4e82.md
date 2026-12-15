---
type: Error
title: Web extraction failed due to backend limitation
description: Attempted to extract content from typesafe.ai blog post
resource: agentmemory://observation/obs_mvl1faxz_8c1e7d1f4e82
tags: ["web scraping", "backend configuration", "tool error handling", "error"]
timestamp: 2026-10-23T14:00:45.859322+00:00
source: agentmemory
session_id: local-65810db2c7e9563b86a8fb4597a2def1a6d4bb57a3bb903b51ef3405c78659a0
importance: 3
confidence: 1
---
# Summary

An attempt to scrape a blog post for information about System One models failed because the active search backend does not support full URL extraction. The agent needs to reconfigure the extraction backend to proceed with web scraping.

## Facts
- The tool web_extract failed to retrieve content from https://typesafe.ai/blog/introducing-system-one-models-and-jev
- The current configuration uses Brave Search (Free) which is restricted to search-only tasks
- Successful extraction requires switching web.extract_backend to firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web scraping
- backend configuration
- tool error handling

_Importance: 3 · Confidence: 1_
