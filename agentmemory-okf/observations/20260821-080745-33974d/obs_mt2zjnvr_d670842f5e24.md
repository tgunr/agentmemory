---
type: FileRead
title: web_server.py catalog build and channel-managed env keys
description: Lines 8900-8960 of hermes_cli/web_server.py
resource: agentmemory://observation/obs_mt2zjnvr_d670842f5e24
tags: ["messaging platform catalog", "channel-managed env keys", "env var UI deduplication", "claves de entorno gestionadas por canales", "fileread"]
timestamp: 2026-08-21T13:28:54.178212+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

Read lines 8900-8960 of web_server.py revealing the messaging platform catalog builder and the _channel_managed_env_keys() function that drives env var visibility separation between the Channels page and the Keys/Env page. Also captured the fixed set of gateway/relay keys that remain on Keys/Settings even though they belong to the messaging category.

## Facts
- Platform catalog builds entries from Platform enum members and platform_registry.plugin_entries(), skipping "local" and deduplicating by value/name
- Catalog entries are sorted using _PLATFORM_ORDER index then name lowercase
- _channel_managed_env_keys() collects env_vars from all messaging platform catalog entries into a frozenset so the Keys/Env page hides those vars to avoid duplication with the Channels page
- _MESSAGING_KEYS_PAGE_KEYS = {"GATEWAY_ALLOW_ALL_USERS", "GATEWAY_PROXY_KEY", "GATEWAY_PROXY_URL"} are cross-cutting gateway/relay knobs kept on Keys/Settings despite using the "messaging" category
- File path: ~/.hermes/hermes-agent/hermes_cli/web_server.py

## Concepts
- messaging platform catalog
- channel-managed env keys
- env var UI deduplication
- claves de entorno gestionadas por canales

## Files
- `~/.hermes/hermes-agent/hermes_cli/web_server.py`

_Importance: 5 · Confidence: 1_
