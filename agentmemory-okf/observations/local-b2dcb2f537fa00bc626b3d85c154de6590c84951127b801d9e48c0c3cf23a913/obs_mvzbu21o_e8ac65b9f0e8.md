---
type: discovery
title: Tool search for Gmail and Calendar returned no matches
description: tool_search with limit 5 found zero lexical matches for two capability queries
resource: agentmemory://observation/obs_mvzbu21o_e8ac65b9f0e8
tags: ["tool_search", "tool discovery", "Gmail search", "Google Calendar events", "discovery"]
timestamp: 2026-11-02T14:00:56.792945+00:00
source: agentmemory
session_id: local-b2dcb2f537fa00bc626b3d85c154de6590c84951127b801d9e48c0c3cf23a913
importance: 2
confidence: 1
---
# Summary

A tool discovery query for Gmail and Google Calendar capabilities produced no lexical matches, so those specific tools were not surfaced. The environment still reports many connected sources and a large tool catalog, indicating the query wording may have been too generic. Retrying with service-specific names and concrete actions is recommended.

## Facts
- tool_search queries were "gmail search email messages" and "google calendar list events" with limit 5.
- Both queries returned zero matches and an empty tools object.
- total_available is 2382 across connected sources; available sources include NextCloud (38), agentmemory (53), browser (1), cloudflare (2182), computer_use (1), docmost (11), image_gen (1), redmine (90), session_search (1), terminal (1), todo (1), web-search-plus (1), and x_search (1).
- The response hint says to retry tool_search with the service name plus a concrete action or object before concluding a capability is unavailable.

## Concepts
- tool_search
- tool discovery
- Gmail search
- Google Calendar events

_Importance: 2 · Confidence: 1_
