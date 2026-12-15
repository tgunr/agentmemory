---
type: discovery
title: Explore Hermes profiles directory structure
description: Listing directory contents of ~/.hermes/profiles/
resource: agentmemory://observation/obs_mthikf3x_0a54456c2d59
tags: ["directory structure", "profile management", "configuration backups", "discovery"]
timestamp: 2026-08-31T17:30:08.633583+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

The user inspected the ~/.hermes/profiles directory to understand the structure and content of different agent profiles. This revealed a pattern of configuration files and directory structures used across various environments like 'develop', 'ollama', and 'systems'.

## Facts
- Multiple Hermes profiles exist: ai, cc, default, develop, ollama, personal, ranch, shop, and systems.
- Each profile contains standard directories: assets, audio_cache, bin, and cache.
- Configuration is managed via config.yaml, often with various backup files (e.g., .bak, .corrupt).
- Authentication state is tracked via auth.json and auth.lock in most profiles.

## Concepts
- directory structure
- profile management
- configuration backups

## Files
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/profiles/ranch/config.yaml`
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 3 · Confidence: 1_
