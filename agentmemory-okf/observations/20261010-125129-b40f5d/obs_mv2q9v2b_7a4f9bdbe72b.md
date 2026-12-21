---
type: CommandRun
title: Hermes Plugin Catalog browsed via browser automation
description: browser_exec ran JS to inspect the plugin catalog page and extract body text
resource: agentmemory://observation/obs_mv2q9v2b_7a4f9bdbe72b
tags: ["Hermes Agent Plugin Catalog", "browser automation", "plugin discovery", "カタログプラグイン", "commandrun"]
timestamp: 2026-10-10T18:28:45.055509+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

A browser automation session navigated to the Hermes Agent Plugin Catalog and executed JavaScript to locate a filter button matching 'All 0', then waited and extracted the first 3000 characters of the page body. The output confirms the catalog structure with 540 plugins across 9 categories and surfaces several pinned community plugins with install commands and repository links. This matters for understanding the available Hermes plugin ecosystem and the Desktop category dominance with 131 plugins.

## Facts
- The Hermes Agent Plugin Catalog lists 540 plugins across 9 categories, updated 42 minutes ago
- Category counts: Desktop 131, Memory 60, Platforms 31, Web & Browser 35, Tools 152, Voice 16, Automation 36, Models 45, General 34
- Official plugins: 10; Community plugins: 530
- Featured plugins include mnemosyne-dashboard (235 stars, maintainer wysie, 4 tools), hermes-resetwatch (80 stars, v0.2.21, maintainer Adolanium), and quota (79 stars)
- JavaScript searched for buttons/links matching /All\s*0/ to find a filter control
- Page body text was captured after a 6-second wait, truncated to 3000 characters
- Workspace directory: /Users/davec/.hermes/cache/browser-use/workspace/20261010_125129_b40f5d

## Concepts
- Hermes Agent Plugin Catalog
- browser automation
- plugin discovery
- カタログプラグイン

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20261010_125129_b40f5d`

_Importance: 4 · Confidence: 1_
