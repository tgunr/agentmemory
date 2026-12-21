---
type: Search
title: Tool search finds catalog manager, no desktop UI status bar matches
description: post_tool_call hook for tool_search
resource: agentmemory://observation/obs_mv2q9e7l_b8ff04946bcd
tags: ["tool_search", "catalog plugin", "desktop UI", "Hermes catalog", "tool discovery", "search"]
timestamp: 2026-10-10T18:28:23.213606+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

A tool_search was run with two queries. The first located manage_catalog in the catalog plugin for finding and installing Hermes catalog plugins and hub skills. The second found no matches but surfaced available sources, including desktop_ui with 8 tools, suggesting the capability may exist under a different query formulation.

## Facts
- Query "catalog plugin install projects" matched tool "manage_catalog" from catalog plugin source
- Query "desktop plugin projects status bar" returned zero lexical matches
- 169 total tools available across connected sources
- Available sources: agentmemory (53), catalog (1), computer_use (1), cronjob (1), desktop_ui (8), docmost (11), kanban (1), project (1), redmine (90), session_search (1), terminal (1)
- manage_catalog can search and install Hermes catalog plugins/hub skills; install requires user approval via an approval card
- Hint advises retrying tool_search with service name plus concrete action or object

## Concepts
- tool_search
- catalog plugin
- desktop UI
- Hermes catalog
- tool discovery

_Importance: 3 · Confidence: 1_
