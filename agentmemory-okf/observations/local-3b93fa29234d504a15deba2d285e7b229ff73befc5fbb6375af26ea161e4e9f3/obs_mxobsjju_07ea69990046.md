---
type: CommandRun
title: Locate Himalaya configuration files
description: Searching for config.toml in home and config directories
resource: agentmemory://observation/obs_mxobsjju_07ea69990046
tags: ["configuration discovery", "himalaya CLI", "config.toml", "commandrun"]
timestamp: 2026-12-15T06:33:42.906849+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 3
confidence: 1
---
# Summary

The terminal was used to search for Himalaya CLI configuration files across the user's home directory and .config folder. This identified the active configuration path and a recent backup.

## Facts
- The primary configuration file is located at /Users/davec/.config/himalaya/config.toml
- A backup file exists at /Users/davec/.config/himalaya/config.toml.bak-20261214-125212
- No Himalaya configuration files were found directly in the home directory (~/.himalaya*)

## Concepts
- configuration discovery
- himalaya CLI
- config.toml

## Files
- `/Users/davec/.config/himalaya/config.toml`
- `/Users/davec/.config/himalaya/config.toml.bak-20261214-125212`

_Importance: 3 · Confidence: 1_
