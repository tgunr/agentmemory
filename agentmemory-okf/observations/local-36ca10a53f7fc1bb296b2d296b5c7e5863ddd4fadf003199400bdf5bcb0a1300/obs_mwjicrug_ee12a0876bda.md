---
type: Error
title: web_extract failure: backend limitation
description: Attempted to extract content from multiple URLs using Brave Search
resource: agentmemory://observation/obs_mwjicrug_ee12a0876bda
tags: ["web extraction", "backend configuration", "web scraping", "error"]
timestamp: 2026-11-16T16:58:51.252230+00:00
source: agentmemory
session_id: local-36ca10a53f7fc1bb296b2d296b5c7e5863ddd4fadf003199400bdf5bcb0a1300
importance: 4
confidence: 1
---
# Summary

The attempt to fetch and parse content from three specific URLs failed because the current web extraction backend (Brave Search) does not support full-page content extraction. The agent needs to reconfigure the extraction backend to a supported service to proceed with information gathering.

## Facts
- The web_extract tool failed for URLs: PMC7428765, foreseehome.com, and alleye.ch
- Error cause: Brave Search (Free) is restricted to search-only operations and cannot perform URL extraction
- Required fix: Change web.extract_backend to firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web extraction
- backend configuration
- web scraping

_Importance: 4 · Confidence: 1_
