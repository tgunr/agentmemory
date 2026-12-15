---
type: discovery
title: Explore Hermes plugin and application directory structure
description: Investigating installed plugins and application support files
resource: agentmemory://observation/obs_mxmwtero_12bb0eb0da80
tags: ["plugin architecture", "filesystem structure", "Hermes plugins", "application support", "discovery"]
timestamp: 2026-12-14T06:46:42.948011+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 3
confidence: 1
---
# Summary

The agent executed a series of directory listings to map out the Hermes plugin ecosystem and local application storage. This provides visibility into where plugin configurations, metadata, and application state are maintained.

## Facts
- Desktop plugins are located in ~/.hermes/desktop-plugins/
- Core plugins are located in ~/.hermes/plugins/
- Application support data resides in ~/Library/Application Support/Hermes/
- Plugins use .hermes-package.json, .hermes-catalog.json, and manifest.json for metadata
- Found plugins: accent-picker, elevenlabs-music, kilo-usage, memory-wiki, homeassistant, google, weixin, qqbot, hermes-mobile-app-connector, web-search-plus

## Concepts
- plugin architecture
- filesystem structure
- Hermes plugins
- application support

## Files
- `~/.hermes/desktop-plugins/`
- `~/.hermes/plugins/`
- `~/Library/Application Support/Hermes/`

_Importance: 3 · Confidence: 1_
