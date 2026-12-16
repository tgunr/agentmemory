---
type: Error
title: Web extraction failed
description: Attempted to extract content from FAA TFR website
resource: agentmemory://observation/obs_mt9zmdyy_cc6c5ce6b353
tags: ["web scraping", "backend configuration", "content extraction", "error"]
timestamp: 2026-08-26T11:05:24.536503+00:00
source: agentmemory
session_id: 20260826_060429_038cf5
importance: 3
confidence: 1
---
# Summary

The attempt to scrape a specific FAA TFR detail page failed because the current web extraction backend (Brave Search) only supports search queries, not full URL content extraction. This prevents the agent from reading the specific TFR details required for the task.

## Facts
- Tool web_extract failed to retrieve content from https://tfr.faa.gov/tfr3/?page=detail_6_7592
- Error caused by using Brave Search (Free) backend which is search-only
- Required fix: Set web.extract_backend to firecrawl, tavily, exa, or parallel

## Concepts
- web scraping
- backend configuration
- content extraction

_Importance: 3 · Confidence: 1_
