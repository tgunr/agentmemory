---
type: discovery
title: Explore Hermes profile directory structures
description: Listing contents of ~/.hermes profiles and plugin-data
resource: agentmemory://observation/obs_mxmthw9q_ca537ccf77d4
tags: ["profile-based architecture", "directory traversal", "agent configuration management", "discovery"]
timestamp: 2026-12-14T05:13:46.910608+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The user executed a shell command to map out the directory structure of the Hermes agent's profiles. This provides visibility into how different user personas/profiles manage their configurations, databases, and plugin data.

## Facts
- Hermes uses a profile-based architecture located in ~/.hermes/profiles/
- Profiles identified include 'ai', 'cc', 'default', and 'designer'
- Common files across profiles include config.yaml, state.db, projects.yaml, and memories
- Profile 'cc' contains additional files like channel_directory.json and mcp-tokens
- Multiple backup files (config.yaml.bak-...) exist, indicating frequent configuration changes

## Concepts
- profile-based architecture
- directory traversal
- agent configuration management

## Files
- `~/.hermes/profiles/ai/`
- `~/.hermes/profiles/cc/`
- `~/.hermes/profiles/default/`
- `~/.hermes/profiles/designer/`

_Importance: 4 · Confidence: 1_
