---
type: Error
title: web_extract failed: Brave Search backend cannot extract URL content
description: Attempted to extract two MacBook Pro docking station guide URLs
resource: agentmemory://observation/obs_my1dr4cx_309cde4fe793
tags: ["web extraction backend configuration", "Brave Search limitations", "error"]
timestamp: 2026-12-24T09:49:36.081869+00:00
source: agentmemory
session_id: local-56eaaf28171b6bf5f647ccbdb08bcfc24907f57dce6630f8badb7927a29256c3
importance: 3
confidence: 1
---
# Summary

The web_extract call failed because the configured Brave Search (Free) backend only supports search, not URL content extraction. To retrieve the docking station guide content, the extract backend must be switched to one of the supported providers (firecrawl, tavily, keenable, exa, or parallel).

## Facts
- Tool: web_extract
- URLs attempted: https://thisusb.com/guides/best-dock-for-macbook-pro and https://storagediskprices.com/best-docking-station-for-macbook-pro/
- Error: "Brave Search (Free) is a search-only backend and cannot extract URL content"
- Remediation: set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel
- Duration: 94 ms

## Concepts
- web extraction backend configuration
- Brave Search limitations

_Importance: 3 · Confidence: 1_
