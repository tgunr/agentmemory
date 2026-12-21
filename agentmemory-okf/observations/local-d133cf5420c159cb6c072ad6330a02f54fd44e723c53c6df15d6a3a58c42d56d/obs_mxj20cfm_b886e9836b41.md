---
type: Search
title: tool_search returns no matches for weather, Gmail, or Calendar queries
description: Cron task queried tool catalog for three capabilities; all three returned zero lexical matches
resource: agentmemory://observation/obs_mxj20cfm_b886e9836b41
tags: ["tool_search", "connected sources inventory", "capability discovery", "weather forecast lookup", "Gmail message search", "Google Calendar events", "cron scheduled task", "MCP server integrations", "search"]
timestamp: 2026-12-11T14:00:59.890652+00:00
source: agentmemory
session_id: local-d133cf5420c159cb6c072ad6330a02f54fd44e723c53c6df15d6a3a58c42d56d
importance: 4
confidence: 1
---
# Summary

A scheduled cron task searched the tool catalog for weather forecasting, Gmail message search, and Google Calendar event listing, but all three queries returned zero lexical matches. The full source inventory shows no dedicated weather or Google Workspace connectors; only web-search-plus, iMCP, and other unrelated sources are connected. Per the hint, a retry using concrete service names/actions (e.g., via iMCP or web-search-plus) may be needed before treating these capabilities as unavailable.

## Facts
- tool_search invoked with limit 3 and queries: "weather current forecast location", "gmail search messages", "google calendar list events"
- All three queries returned empty matches arrays; total_available tools = 3402
- No weather, Gmail/email, or Google Calendar source appears in the connected sources list
- Connected sources and tool counts: cloudflare (3083), comfyui (100), redmine (90), agentmemory (54), iMCP (21), BTT (18), docmost (11), apple-mcp (8), elevenlabs_music (8), browser (1), computer_use (1), image_gen (1), session_search (1), terminal (1), todo (1), tts (1), web-search-plus (1), x_search (1)
- Hint suggests retrying with service name plus concrete action before concluding capability is unavailable
- Possibly relevant alternatives present: web-search-plus (1 tool) and iMCP (21 tools, may include Apple integrations)
- Call succeeded (status ok, 419 ms, no error) under task_id cron:a9b330e497a5:2e7529aa48d040d9bcee57afb46ed9b9

## Concepts
- tool_search
- connected sources inventory
- capability discovery
- weather forecast lookup
- Gmail message search
- Google Calendar events
- cron scheduled task
- MCP server integrations

_Importance: 4 · Confidence: 1_
