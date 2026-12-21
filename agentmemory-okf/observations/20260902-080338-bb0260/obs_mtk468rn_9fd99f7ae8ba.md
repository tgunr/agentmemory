---
type: Search
title: Hermes config file discovery via find
description: Searched ~/.hermes for config, yaml, yml, and json files up to maxdepth 3
resource: agentmemory://observation/obs_mtk468rn_9fd99f7ae8ba
tags: ["file discovery", "configuration management", "Hermes configuration", "search"]
timestamp: 2026-09-02T13:10:31.133855+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 3
confidence: 1
---
# Summary

A terminal find command enumerated configuration and data files under ~/.hermes to understand the Hermes setup. It surfaced numerous config backups (some marked corrupt), cache artifacts, pairing state, desktop-ssh locks, and plugin definitions, indicating an established but potentially cluttered Hermes configuration directory.

## Facts
- Command: find ~/.hermes -maxdepth 3 -type f \( -name 'config.*' -o -name '*.yaml' -o -name '*.yml' -o -name '*.json' \) 2>/dev/null | head -200
- Found config.yaml.corrupt backups dated 20260827 and multiple config.yaml.bak variants
- Found desktop-ssh backend.lock.json files for multiple sessions
- Found cache files including model catalog, endpoint metadata, and computer_use elements
- Found plugin config at ~/.hermes/plugins/agentmemory_observer/plugin.yaml
- Output was truncated after listing approximately 60 files

## Concepts
- file discovery
- configuration management
- Hermes configuration

## Files
- `/Users/davec/.hermes/config.yaml.corrupt.20260827-094143.bak`
- `/Users/davec/.hermes/config.yaml.bak`
- `/Users/davec/.hermes/plugins/agentmemory_observer/plugin.yaml`
- `/Users/davec/.hermes/cache/model_catalog.json`
- `/Users/davec/.hermes/cache/computer_use/elements_1f260a9fe73e480984bcf1d8daf088a7.json`
- `/Users/davec/.hermes/desktop-ssh/90a45e722901c3897c0e9bf6669bcd4d/backend.lock.json`

_Importance: 3 · Confidence: 1_
