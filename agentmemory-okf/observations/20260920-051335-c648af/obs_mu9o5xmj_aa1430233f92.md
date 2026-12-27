---
type: Search
title: Grep search for provider usage and display references in server.py
description: Searched tui_gateway/server.py for provider_usage, _PROVIDER_USAGE_FEED, and display patterns
resource: agentmemory://observation/obs_mu9o5xmj_aa1430233f92
tags: ["provider usage tracking", "display configuration", "TUI gateway", "search"]
timestamp: 2026-09-20T10:24:23.416803+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 4
confidence: 1
---
# Summary

A terminal grep command searched server.py for references to provider usage tracking and display configuration. The search revealed a _PROVIDER_USAGE_FEED caching mechanism that reads kilo_usage_status.json for usage display data, and multiple _display_cfg() calls that gate TUI UI features such as mouse tracking, memory notifications, and reasoning display.

## Facts
- Command searched /Users/davec/.hermes/hermes-agent/tui_gateway/server.py using grep -n for provider_usage, _PROVIDER_USAGE_FEED, and display
- _PROVIDER_USAGE_FEED dict defined at line 1935 with keys path, mtime, and data
- _provider_usage_fields function at line 1938 reads from kilo_usage_status.json and returns provider_usage fields
- _display_cfg function at line 325 loads the display section of behavioral config
- Provider usage fields merged into usage dict at line 2026
- Display configuration gates features like mouse tracking, memory notifications, show_reasoning, and interim assistant messages

## Concepts
- provider usage tracking
- display configuration
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
