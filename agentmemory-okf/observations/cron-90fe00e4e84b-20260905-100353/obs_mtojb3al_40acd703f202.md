---
type: Error
title: web_extract failed: firecrawl plugin disabled
description: Attempted to extract https://raw.githubusercontent.com/pimalaya/himalaya/main/config.sample.toml
resource: agentmemory://observation/obs_mtojb3al_40acd703f202
tags: ["web extraction backend", "firecrawl plugin", "hermes plugins enable", "error"]
timestamp: 2026-09-05T15:25:16.262342+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

The web_extract tool attempted to fetch a GitHub raw config file but failed because the firecrawl backend plugin is disabled in the Hermes configuration. The error provides a clear remediation path via plugin enablement or removing the plugin from the disabled list.

## Facts
- Tool: web_extract
- Error: web.extract_backend is set to 'firecrawl', but its plugin ('web/firecrawl') is disabled in config
- Suggested fix: hermes plugins enable web/firecrawl
- Alternative fix: remove web/firecrawl from plugins.disabled

## Concepts
- web extraction backend
- firecrawl plugin
- hermes plugins enable

_Importance: 5 · Confidence: 1_
