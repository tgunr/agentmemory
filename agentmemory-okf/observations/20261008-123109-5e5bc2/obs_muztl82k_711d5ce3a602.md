---
type: discovery
title: Locate Kilo configuration and installation paths
description: Searching for configuration files and directories related to 'kilo'
resource: agentmemory://observation/obs_muztl82k_711d5ce3a602
tags: ["configuration management", "directory structure discovery", "@kilocode", "discovery"]
timestamp: 2026-10-08T17:38:15.447249+00:00
source: agentmemory
session_id: 20261008_123109_5e5bc2
importance: 4
confidence: 1
---
# Summary

The agent performed a broad search for all directories and files matching "kilo" to identify the application's configuration surface and installation footprint. This helps determine where settings, plugins, and workspace data are stored.

## Facts
- Primary configuration directory is ~/.config/kilo
- Contains kilo.json and kilo.jsonc files
- ~/.kilo is a symlink to .startup/.kilo
- Application Support directories for 'Kilo Code' and 'kilo-code' do not exist
- Found @kilocode packages in node_modules and bun cache

## Concepts
- configuration management
- directory structure discovery
- @kilocode

## Files
- `~/.config/kilo/kilo.json`
- `~/.config/kilo/kilo.jsonc`
- `~/.config/kilo/package.json`

_Importance: 4 · Confidence: 1_
