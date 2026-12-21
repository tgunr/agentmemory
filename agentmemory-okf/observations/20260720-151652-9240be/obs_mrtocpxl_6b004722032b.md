---
type: discovery
title: Viewed hermes-service-debugging skill (v1.7.0)
description: post_tool_call hook, skill_view tool
resource: agentmemory://observation/obs_mrtocpxl_6b004722032b
tags: ["Hermes services debugging", "Port configuration (REST API 3111, viewer 3113)", "StateModule (Redis vs file-based state)", "AGENTMEMORY_DATA_DIR vs repo data directory", "iii-config.yaml store_method", "launchd environment variables", "Native-module ABI mismatch", "Adapter-schema silent-fallback", "discovery"]
timestamp: 2026-07-20T20:25:56.545420+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

The agent viewed the hermes-service-debugging skill, which documents how to troubleshoot Hermes services (agentmemory, iii-engine, MCP servers) when data doesn't load, ports are wrong, or API calls silently fail. It covers the REST/viewer port split, state storage backends, data directory resolution, launchd env differences, native-module ABI issues, and silent-fallback patterns, with links to specialized reference guides for specific failure modes.

## Facts
- Skill name: hermes-service-debugging, version 1.7.0, author Hermes Agent, license MIT
- Tags: debugging, hermes-agent, services, port-conflicts, data-loading, native-modules; related skill: systematic-debugging
- Hermes services split: REST API on port 3111, viewer UI on port 3113
- State stored by iii-engine StateModule; store_method in iii-config.yaml chooses Redis (state:mem:* keys) or file-based (.bin JSON under state_store.db/, scope colon URL-encoded e.g. mem%3Asessions.bin)
- AGENTMEMORY_DATA_DIR is usually NOT the repo's data/state_store.db/; repo copy is empty at build time
- Launchd services have different env var handling than manual starts
- Covers native-module ABI mismatches and adapter-schema silent-fallback traps
- References multiple debugging guides: reading-state-store-bin-files, data-path-resolution, hermes-agentmemory-session-mismatch, embedding-providers, kilo-code-integration, viewer-dashboard-stuck-at-zero, viewer-tab-empty-but-dashboard-populated

## Concepts
- Hermes services debugging
- Port configuration (REST API 3111, viewer 3113)
- StateModule (Redis vs file-based state)
- AGENTMEMORY_DATA_DIR vs repo data directory
- iii-config.yaml store_method
- launchd environment variables
- Native-module ABI mismatch
- Adapter-schema silent-fallback

## Files
- `hermes-service-debugging`

_Importance: 5 · Confidence: 1_
