---
type: Error
title: Web search failed: Firecrawl plugin disabled
description: Attempted to research Himalaya config for sending mail and saving copies to Gmail Sent Messages
resource: agentmemory://observation/obs_mtoj5ptx_8c61cfc65b52
tags: ["web search", "Firecrawl plugin", "Hermes configuration", "Himalaya mail client", "error"]
timestamp: 2026-09-05T15:21:05.529782+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 2
confidence: 1
---
# Summary

The requested web search could not run because the Firecrawl search backend plugin is disabled. This blocks research into Himalaya configuration options for the sent folder and message saving behavior until the plugin is enabled or the backend is changed.

## Facts
- The web_search query was: himalaya config "sent" folder option "message.send" "save copy" gmail "Sent Messages"
- The search backend is set to 'firecrawl', but its plugin 'web/firecrawl' is disabled in config.
- The error says to re-enable it with `hermes plugins enable web/firecrawl` or remove it from plugins.disabled.

## Concepts
- web search
- Firecrawl plugin
- Hermes configuration
- Himalaya mail client

_Importance: 2 · Confidence: 1_
