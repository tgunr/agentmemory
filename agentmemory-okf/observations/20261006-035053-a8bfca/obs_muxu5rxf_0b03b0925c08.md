---
type: discovery
title: Kilo Configuration and Session Directory Discovery
description: Exploring application settings and session storage paths
resource: agentmemory://observation/obs_muxu5rxf_0b03b0925c08
tags: ["application data directory", "configuration management", "session persistence", "kilo configuration", "discovery"]
timestamp: 2026-10-07T08:18:41.954164+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 4
confidence: 1
---
# Summary

The command inspected the local project's Kilo configuration and mapped out the application's data directories. This identifies where session state, plugin settings, and core preferences are persisted on the system.

## Facts
- Project configuration at /Users/davec/Desktop/DXF/imgtagplus/.kilo/kilo.jsonc has indexing enabled.
- Application data is stored in /Users/davec/Library/Application Support/Kilo Desktop.
- Kilo session files and plugin states (models, onboarding, layout presets, notebook state) are located in the Application Support directory.
- Local configuration files include kilo.json and kilo.jsonc in ~/.config/kilo.

## Concepts
- application data directory
- configuration management
- session persistence
- kilo configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.kilo/kilo.jsonc`
- `/Users/davec/Library/Application Support/Kilo Desktop/preferences.json`
- `/Users/davec/Library/Application Support/Kilo Desktop/plugins/notebook/notebook-state.json`
- `/Users/davec/.config/kilo/kilo.jsonc`

_Importance: 4 · Confidence: 1_
