---
type: CommandRun
title: Listed Hermes plugins directory to find memory-related plugins
description: executed ls -la ~/.hermes/plugins/ and grep -i mem
resource: agentmemory://observation/obs_mxvxfauf_883337871eb6
tags: ["Hermes plugins directory", "agentmemory_observer", "memory-wiki", "plugin discovery", "commandrun"]
timestamp: 2026-12-20T14:13:39.877986+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

Executed a terminal command via hermes_tools to list the ~/.hermes/plugins/ directory and filter for memory-related plugins. The listing revealed two relevant plugins: agentmemory_observer and memory-wiki, among 22 total plugin directories. This appears to be reconnaissance to understand what memory/plugin infrastructure is available in the Hermes environment.

## Facts
- Command: ls -la ~/.hermes/plugins/ | head -40; echo ---; ls ~/.hermes/plugins | grep -i mem
- Exit code: 0, duration: 0.13 seconds, output bytes: 1402
- Directory ~/.hermes/plugins/ contains 22 plugin directories including .install-metadata.json
- Two memory-related plugins identified: agentmemory_observer and memory-wiki
- Other notable plugins: cua-spaces, elevenlabs-music, google, homeassistant, kanban-empowered, obsidian, qqbot, web-search-plus

## Concepts
- Hermes plugins directory
- agentmemory_observer
- memory-wiki
- plugin discovery

## Files
- `~/.hermes/plugins/agentmemory_observer`
- `~/.hermes/plugins/memory-wiki`
- `~/.hermes/plugins/.install-metadata.json`

_Importance: 4 · Confidence: 1_
