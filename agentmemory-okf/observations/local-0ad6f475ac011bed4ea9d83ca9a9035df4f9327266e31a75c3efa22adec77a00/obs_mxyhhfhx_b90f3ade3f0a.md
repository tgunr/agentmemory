---
type: discovery
title: List Hermes plugin directories and plugin-data contents
description: Inspected the develop profile plugin layout under ~/.hermes
resource: agentmemory://observation/obs_mxyhhfhx_b90f3ade3f0a
tags: ["Hermes plugin ecosystem", "plugin directory structure", "profile-scoped plugins", "plugin data directory", "discovery"]
timestamp: 2026-12-22T09:10:43.893419+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

A terminal command enumerated the Hermes plugin directories for the develop profile, revealing 21 plugins under the profile-scoped plugins directory and 20 under the global plugins directory. Only whiteboard appears in the profile plugin-data directory. This establishes the plugin install and data layout for future configuration or troubleshooting.

## Facts
- ~/.hermes/profiles/develop/plugins contains 21 plugins: advanced-delegation, agentmemory, agentmemory_observer, apple-doc-plugin, cua-spaces, elevenlabs-music, fast-jev, google, hermes-mobile-app-connector, homeassistant, image_gen, kanban-empowered, kanban-graph, memory-wiki, obsidian, personal-assistant, qqbot, reminders-kanban, web-search-plus, weixin, whiteboard
- ~/.hermes/plugins contains the same list except advanced-delegation (20 entries)
- ~/.hermes/profiles/develop/plugin-data contains only whiteboard
- Command exited 0 with no errors

## Concepts
- Hermes plugin ecosystem
- plugin directory structure
- profile-scoped plugins
- plugin data directory

## Files
- `~/.hermes/profiles/develop/plugins`
- `~/.hermes/plugins`
- `~/.hermes/profiles/develop/plugin-data`

_Importance: 2 · Confidence: 1_
