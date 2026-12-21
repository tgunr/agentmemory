---
type: Error
title: Web extract failed: Brave Search Free is search-only
description: web_extract tool could not retrieve GitHub URL content
resource: agentmemory://observation/obs_mv2q97bk_8d8e8619c53d
tags: ["web content extraction", "search backend limitation", "web.extract_backend configuration", "error"]
timestamp: 2026-10-10T18:28:14.285273+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

The web_extract tool failed when attempting to fetch content from two GitHub URLs because the configured Brave Search (Free) backend only supports search operations, not content extraction. The error message instructs to set web.extract_backend to a content-capable service such as firecrawl, tavily, keenable, exa, or parallel. No documentation content was retrieved.

## Facts
- Tool called: web_extract
- Requested URLs: https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/desktop.md and https://github.com/drewdah/hermes-projects-manager
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Required config: set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel
- Result: success=false, no content extracted

## Concepts
- web content extraction
- search backend limitation
- web.extract_backend configuration

_Importance: 3 · Confidence: 1_
