---
type: CommandRun
title: Inspected AgentMemory plugin configuration loading
description: Read ~/.hermes/profiles/develop/plugins/agentmemory/__init__.py lines 140-200 and grepped for config/json/path usage
resource: agentmemory://observation/obs_mxvxfhw7_b76119a34c43
tags: ["AgentMemory plugin configuration", "agentmemory.json config file", "Bearer token API authentication", "environment variable override", "commandrun"]
timestamp: 2026-12-20T14:13:49.012391+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 6
confidence: 1
---
# Summary

Retrieved and searched the AgentMemory plugin source to understand how configuration is loaded and how API calls are authenticated. The plugin reads agentmemory.json from the profile home, supports AGENTMEMORY_URL/AGENTMEMORY_SECRET environment overrides, and sends signed JSON requests to a configurable base URL with redirect refusal. This matters for understanding memory backend connectivity and secret handling.

## Facts
- File inspected: ~/.hermes/profiles/develop/plugins/agentmemory/__init__.py
- _configuration() reads saved config from {home}/agentmemory.json, falling back to {} on OSError/UnicodeDecodeError/JSONDecodeError
- Base URL resolution order: AGENTMEMORY_URL env var, saved config url, DEFAULT_BASE_URL; trailing slash stripped
- AGENTMEMORY_SECRET env var is used for Bearer Authorization in _api() requests
- _api() POSTs JSON to {base}/agentmemory/{path} with a custom _NoRedirect opener that refuses HTTP redirects
- Config write path around line 344 saves {"url": ...} to agentmemory.json after _validate_url check

## Concepts
- AgentMemory plugin configuration
- agentmemory.json config file
- Bearer token API authentication
- environment variable override

## Files
- `~/.hermes/profiles/develop/plugins/agentmemory/__init__.py`

_Importance: 6 · Confidence: 1_
