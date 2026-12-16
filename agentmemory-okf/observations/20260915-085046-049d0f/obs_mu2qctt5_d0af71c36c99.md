---
type: Error
title: web_extract failure: unsupported backend
description: Attempted to extract content from pricing and subscription URLs
resource: agentmemory://observation/obs_mu2qctt5_d0af71c36c99
tags: ["web scraping backend configuration", "tool error handling", "error"]
timestamp: 2026-09-15T13:51:21.019609+00:00
source: agentmemory
session_id: 20260915_085046_049d0f
importance: 4
confidence: 1
---
# Summary

The web_extract tool failed because the configured Brave Search backend cannot scrape page content. This prevents the agent from accessing pricing and subscription details from the provided URLs.

## Facts
- The current web extraction backend is set to Brave Search (Free)
- Brave Search (Free) is restricted to search-only functionality and does not support URL content extraction
- Required backends for extraction include firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web scraping backend configuration
- tool error handling

_Importance: 4 · Confidence: 1_
