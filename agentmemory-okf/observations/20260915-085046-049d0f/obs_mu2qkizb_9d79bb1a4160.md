---
type: Error
title: Web extraction failed due to backend configuration
description: Attempted to extract content from pricing and calculator pages
resource: agentmemory://observation/obs_mu2qkizb_9d79bb1a4160
tags: ["web scraping", "tool configuration", "content extraction backend", "error"]
timestamp: 2026-09-15T13:57:20.274261+00:00
source: agentmemory
session_id: 20260915_085046_049d0f
importance: 3
confidence: 1
---
# Summary

The attempt to scrape pricing and calculator information from kilo.ai failed because the current search backend does not support full URL content extraction. This prevents the agent from accessing the specific data needed from these pages.

## Facts
- The web_extract tool failed to process the provided URLs: https://kilo.ai/pricing/kilo-pass and https://kilo.ai/calculator
- Brave Search (Free) is restricted to search-only functionality and lacks content extraction capabilities
- Required fix is to set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web scraping
- tool configuration
- content extraction backend

_Importance: 3 · Confidence: 1_
