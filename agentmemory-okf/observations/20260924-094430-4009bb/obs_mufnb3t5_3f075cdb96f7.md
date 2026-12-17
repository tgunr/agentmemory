---
type: discovery
title: Explore Hermes system profile directory
description: Scanning /Users/davec/.hermes/profiles/systems for structure and configuration
resource: agentmemory://observation/obs_mufnb3t5_3f075cdb96f7
tags: ["system profile directory", "plugin architecture", "model metadata caching", "agent workspace", "hermes profiles", "discovery"]
timestamp: 2026-09-24T14:47:02.148277+00:00
source: agentmemory
session_id: 20260924_094430_4009bb
importance: 5
confidence: 1
---
# Summary

The user performed a recursive search of the Hermes system profile directory to understand the environment's structure. The results reveal a complex system architecture involving plugins, model metadata caches, and persistent state databases.

## Facts
- The directory contains various sub-profiles: home, pairing, sandboxes, pets, skins, and workspace.
- A cache directory exists containing metadata for models, MCP schemas, and tool discovery.
- Plugin system detected under /plugins/agentmemory_observer/.
- Database files detected: verification_evidence.db and state.db.
- Workspace contains structured user directories like pvedavec with archive, deliverables, and notes.

## Concepts
- system profile directory
- plugin architecture
- model metadata caching
- agent workspace
- hermes profiles

## Files
- `/Users/davec/.hermes/profiles/systems/config.yaml.bak-20260827-061040`
- `/Users/davec/.hermes/profiles/systems/state.db`
- `/Users/davec/.hermes/profiles/systems/verification_evidence.db`
- `/Users/davec/.hermes/profiles/systems/plugins/agentmemory_observer/plugin.yaml`
- `/Users/davec/.hermes/profiles/systems/cache/mcp_schema_cache.json`

_Importance: 5 · Confidence: 1_
