---
type: FileRead
title: Read merge_platform_sections in gateway/config_loader.py
description: Inspected platform config merging logic (lines 149-260)
resource: agentmemory://observation/obs_mxma99kg_22e90d433faa
tags: ["config merging", "platform config", "gateway config loader", "fileread"]
timestamp: 2026-12-13T20:15:11.536177+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

Inspected the platform-section merging implementation in gateway/config_loader.py. It consolidates platform config from multiple locations into gw_data["platforms"], with deep-merged extra and explicit-enabled markers, supporting nested-only and top-level adapter-key configs.

## Facts
- Function merge_platform_sections(yaml_cfg, gateway_cfg, gw_data, *, also=frozenset()) returns platforms_data dict
- Merges platform blocks from gateway.platforms.*, top-level platforms.*, and gateway.<platform> subsections in that order (later wins; extra deep-merged)
- An enabled key in any block sets merged_extra["_enabled_explicit"] marker consumed by env pass
- Top-level adapter keys (e.g. gateway.api_server.port: 8642) reach extra in PlatformConfig.from_dict
- also names platforms whose gateway.<platform> shorthand counts even without registered adapter
- Helper _is_platform_name validates key via Platform(key); platform_section returns (section, is_toplevel)

## Concepts
- config merging
- platform config
- gateway config loader

## Files
- `gateway/config_loader.py`

_Importance: 3 · Confidence: 1_
