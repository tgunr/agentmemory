---
type: Error
title: web_extract failed due to backend limitation
description: Attempted to extract content from Upstartepoxy product and tutorial URLs
resource: agentmemory://observation/obs_mt4eyd2k_c7b0879575ab
tags: ["web scraping", "backend configuration", "extraction backend", "error"]
timestamp: 2026-08-22T13:28:00.423164+00:00
source: agentmemory
session_id: 20260822_082743_7eb156
importance: 4
confidence: 1
---
# Summary

The attempt to scrape product and tutorial information from upstartepoxy.com failed because the current web extraction backend (Brave Search Free) does not support URL content extraction. The system requires a configuration change to a capable extraction backend.

## Facts
- Tool used: web_extract
- Error: Brave Search (Free) is restricted to search-only operations
- Required fix: Change web.extract_backend to firecrawl, tavily, exa, or parallel

## Concepts
- web scraping
- backend configuration
- extraction backend

_Importance: 4 · Confidence: 1_
