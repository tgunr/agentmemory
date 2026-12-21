---
type: FileRead
title: Viewer feature flags and footer feedback logic
description: Read of agentmemory viewer HTML covering flag rendering and click handlers
resource: agentmemory://observation/obs_mrtmc0kg_8c2f29958b9d
tags: ["feature flag banners", "viewer frontend", "JavaScript event delegation", "GitHub issue form", "config flags API", "health endpoint livez", "fileread"]
timestamp: 2026-07-20T19:29:24.444819+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 2
confidence: 1
---
# Summary

The observation exposes frontend logic in the agentmemory viewer for feature flag banners and footer-based bug reporting. It shows how flag configuration and health data are fetched, rendered, and controlled through delegated click events. This is a routine read of viewer UI code and the output was truncated before the full handler list.

## Facts
- Read /Volumes/AI/agentmemory/src/viewer/index.html from offset 3820 with limit 120; output was truncated after the start of an expand-node handler.
- renderFlagBanners constructs a feature flag toggle button with expand/collapse text and arrow, and a flag-list div with id flag-list and optional open class.
- fetchFlags calls apiGet for config/flags and livez, stores them in state.flagsConfig and state.livez, then renders flag banners and updates the footer.
- updateFooter sets the footer version as v plus cfg.version or a question mark and builds an encoded GitHub issue body with version, provider, embedding provider, flag key and enabled state, user agent, and bug report sections.
- The issue link targets https://github.com/rohitg00/agentmemory/issues/new with title prefixed by [viewer] and an encoded body.
- Click handlers process data-dismiss-flag by calling dismissFlags and rerendering banners, and data-action toggle-flags by switching the flag-banners host data-expanded between 0 and 1 and rerendering.
- A delegated data-action handler maps toggle-theme, refresh-dashboard, zoom-graph using data-dir, recenter-graph, rebuild-graph, and expand-node using data-node-id to corresponding functions.

## Concepts
- feature flag banners
- viewer frontend
- JavaScript event delegation
- GitHub issue form
- config flags API
- health endpoint livez

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 2 · Confidence: 1_
