---
type: Search
title: Tool search found no matches for weather, Gmail, or Calendar
description: Capability lookup across connected tool sources during a cron task
resource: agentmemory://observation/obs_mxg74r9n_643cb77205dc
tags: ["tool_search", "capability discovery", "Gmail search", "Google Calendar events", "weather forecast", "search"]
timestamp: 2026-12-09T14:01:05.291121+00:00
source: agentmemory
session_id: local-35e4da960e0a3d8c9e3d9289a4badb86946493f309283e84600df9a0c7854cb8
importance: 3
confidence: 1
---
# Summary

The agent attempted to discover weather, Gmail, and Google Calendar capabilities through tool_search, but all three lexical queries returned no matches. The available-source list confirms many tools are connected, and the search guidance recommends retrying with more specific service-plus-action queries rather than treating these capabilities as unavailable.

## Facts
- Queries searched: "weather current forecast local", "gmail search messages", and "google calendar list events".
- Each query returned zero lexical matches, although 3,402 tools are available across connected sources.
- Available sources include agentmemory (54 tools), apple-mcp (8), browser (1), cloudflare (3,083), comfyui (100), docmost (11), iMCP (21), redmine (90), terminal (1), web-search-plus (1), x_search (1), and others.
- The tool hint advises retrying with a service name plus a concrete action or object before concluding the capability is unavailable.
- The call succeeded with status "ok" in 1,085 ms under cron task a9b330e497a5:19fd5b6ae34b442bbd89f8cec14526fe.

## Concepts
- tool_search
- capability discovery
- Gmail search
- Google Calendar events
- weather forecast

_Importance: 3 · Confidence: 1_
