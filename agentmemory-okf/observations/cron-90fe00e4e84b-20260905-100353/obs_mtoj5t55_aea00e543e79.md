---
type: Error
title: Web search failed: firecrawl plugin disabled
description: Search for Himalaya CLI config folder option returned no results due to disabled backend plugin
resource: agentmemory://observation/obs_mtoj5t55_aea00e543e79
tags: ["web search backend", "firecrawl plugin", "plugin configuration disable", "Himalaya CLI", "SMTP folder option", "error"]
timestamp: 2026-09-05T15:21:09.828392+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 2
confidence: 1
---
# Summary

The web search attempt for Himalaya CLI configuration details failed because the configured Firecrawl search backend plugin is disabled. No information about the folder or SMTP options was retrieved, so the search needs to be rerun after fixing the plugin configuration or using another backend.

## Facts
- Tool was web_search with query "himalaya CLI config save sent folder smtp \"folder\" option" and limit 5.
- Search failed with success=false before returning any results.
- web.search_backend is set to 'firecrawl', but plugin 'web/firecrawl' is disabled in config.
- Re-enable with `hermes plugins enable web/firecrawl`, or remove it from plugins.disabled.

## Concepts
- web search backend
- firecrawl plugin
- plugin configuration disable
- Himalaya CLI
- SMTP folder option

_Importance: 2 · Confidence: 1_
