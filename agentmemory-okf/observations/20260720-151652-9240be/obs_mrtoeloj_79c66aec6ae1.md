---
type: FileRead
title: Viewed hermes-service-debugging skill from SKILL.md
description: skill_view tool retrieved debugging skill content
resource: agentmemory://observation/obs_mrtoeloj_79c66aec6ae1
tags: ["hermes-service-debugging", "port conflicts", "state store", "iii-engine", "agentmemory", "launchd env vars", "native-module ABI", "fileread"]
timestamp: 2026-07-20T20:27:24.348453+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

The skill_view tool read the hermes-service-debugging skill from SKILL.md, returning a comprehensive debugging guide for Hermes services including port configuration, state store resolution, launchd env var differences, native-module ABI issues, and references to multiple diagnostic documents for session mismatches, embedding providers, viewer dashboard bugs, and Kilo Code integration.

## Facts
- Skill name: hermes-service-debugging, version 1.7.0, author Hermes Agent, MIT license
- Covers Hermes services (agentmemory, iii-engine, MCP servers) debugging: data not loading, wrong ports, silent API failures
- REST API port is 3111, viewer UI port is 3113; port conflicts cause silent fallback to wrong port
- State stored by iii-engine StateModule: Redis-backed (state:mem:* keys) or file-based per store_method in iii-config.yaml
- File-based: per-scope .bin JSON files under state_store.db/ with URL-encoded scope colons (e.g. mem%3Asessions.bin)
- Canonical data dir AGENTMEMORY_DATA_DIR is usually NOT repo's data/state_store.db/ (repo copy empty at build time)
- Launchd services have different env var handling than manual starts; native-module ABI mismatches and adapter-schema silent-fallback traps covered

## Concepts
- hermes-service-debugging
- port conflicts
- state store
- iii-engine
- agentmemory
- launchd env vars
- native-module ABI

## Files
- `SKILL.md`

_Importance: 3 · Confidence: 1_
