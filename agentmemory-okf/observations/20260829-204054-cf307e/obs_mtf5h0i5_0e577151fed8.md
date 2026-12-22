---
type: CommandRun
title: Inspected Hermes workspace and project configuration files
description: Searched ~/.hermes and ~/Library/Application Support/Hermes for workspace definitions, Home project references, and project lists
resource: agentmemory://observation/obs_mtf5h0i5_0e577151fed8
tags: ["Hermes workspace configuration", "project-dir.json", "workspaces.json", "commandrun"]
timestamp: 2026-08-30T01:48:02.378811+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect Hermes workspace configuration and search for a 'Home' project reference. The workspaces.json file defines 8 workspaces but none named 'Home'. A broader search found 'Home' references across multiple Hermes files including state.db and webui/workspaces.json. Several non-cache configuration JSON files exist in Library/Application Support/Hermes, notably project-dir.json, which may contain project directory mappings.

## Facts
- workspaces.json at /Users/davec/.hermes/profiles/systems/webui_state/workspaces.json lists 8 workspaces: davec, systems-workspace, mini, pro, pveroot, pvedavec, redline, mikrotik
- No 'Home' project found directly; references to "Home" appear in state.db, webui/workspaces.json, skill docs, and index-cache files
- Preferences plist at ~/Library/Application Support/Hermes/Preferences contains no project entries
- Non-cache Hermes JSON files found include project-dir.json, connections.json, connection.json, active-profile.json, zoom-state.json, native-theme.json, and others
- Current working directory after command: /Users/davec

## Concepts
- Hermes workspace configuration
- project-dir.json
- workspaces.json

## Files
- `/Users/davec/.hermes/profiles/systems/webui_state/workspaces.json`
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/webui/workspaces.json`
- `/Users/davec/Library/Application Support/Hermes/project-dir.json`
- `/Users/davec/Library/Application Support/Hermes/connections.json`
- `/Users/davec/Library/Application Support/Hermes/active-profile.json`

_Importance: 5 · Confidence: 1_
