---
type: discovery
title: Viewed hermes-service-debugging skill (v1.7.0)
description: Skill retrieved via skill_view tool for debugging Hermes services
resource: agentmemory://observation/obs_mrtoulj3_043a2b9c23e6
tags: ["Hermes service debugging", "port configuration (REST API 3111, viewer 3113)", "state store resolution (AGENTMEMORY_DATA_DIR vs repo data/)", "native-module ABI mismatch", "adapter-schema silent fallback", "launchd environment variables", "discovery"]
timestamp: 2026-07-20T20:39:50.650208+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-service-debugging skill document which provides debugging guidance for Hermes services (agentmemory, iii-engine, MCP servers) covering port splits, state store resolution, launchd environment variables, native-module ABI mismatches, and adapter-schema silent fallbacks. The skill lists common failure symptoms and references multiple diagnostic documents for data path, session mismatch, embedding providers, Kilo Code integration, and viewer dashboard issues.

## Facts
- Skill name: hermes-service-debugging, version 1.7.0, author: Hermes Agent, license: MIT
- Tags: debugging, hermes-agent, services, port-conflicts, data-loading, native-modules; related skill: systematic-debugging
- Hermes services split REST API port (3111) and viewer UI port (3113)
- State stored by iii-engine StateModule: Redis-backed (state:mem:* keys) or file-based per-scope .bin JSON under state_store.db/ with URL-encoded scope colons (e.g. mem%3Asessions.bin)
- AGENTMEMORY_DATA_DIR canonical data dir is usually not the repo's data/state_store.db/ (repo copy is empty at build time)
- Covers launchd env var handling, native-module ABI mismatches, adapter-schema silent-fallback traps
- References include reading-state-store-bin-files.md, data-path-resolution.md, hermes-agentmemory-session-mismatch.md, embedding-providers.md, kilo-code-integration.md, viewer-dashboard-stuck-at-zero.md, viewer-tab-empty-but-dashboard-populated.md

## Concepts
- Hermes service debugging
- port configuration (REST API 3111, viewer 3113)
- state store resolution (AGENTMEMORY_DATA_DIR vs repo data/)
- native-module ABI mismatch
- adapter-schema silent fallback
- launchd environment variables

## Files
- `references/reading-state-store-bin-files.md`
- `references/data-path-resolution.md`
- `references/hermes-agentmemory-session-mismatch.md`
- `references/embedding-providers.md`
- `references/kilo-code-integration.md`
- `references/viewer-dashboard-stuck-at-zero.md`
- `references/viewer-tab-empty-but-dashboard-populated.md`

_Importance: 5 · Confidence: 1_
