---
type: CommandRun
title: Web extraction failed due to search-only backend
description: web_extract tool attempted to fetch content from evermorestud.io
resource: agentmemory://observation/obs_mxuxqehd_2b7e3ffd7207
tags: ["web content extraction", "backend configuration", "Brave Search", "commandrun"]
timestamp: 2026-12-19T21:34:31.633180+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

The web_extract tool was invoked to extract content from a URL but returned an error because the configured backend (Brave Search Free) only supports search, not URL content extraction. The error message instructs to set web.extract_backend to one of firecrawl, tavily, keenable, exa, or parallel to enable extraction.

## Facts
- Tool: web_extract
- Target URL: https://evermorestud.io/powder-coat-filled-laser-engraves/
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, or parallel
- Duration: 124ms; status: error

## Concepts
- web content extraction
- backend configuration
- Brave Search

_Importance: 3 · Confidence: 1_
