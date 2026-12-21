---
type: FileRead
title: Read Hermes profile config lines 848-877
description: Configuration excerpt for /Users/davec/.hermes/profiles/cc/config.yaml
resource: agentmemory://observation/obs_mu9jh1u8_a6f52ce91c11
tags: ["YAML configuration", "MCP servers", "Bitwarden secrets management", "paste collapse thresholds", "plugin toolsets", "fileread"]
timestamp: 2026-09-20T08:13:04.013825+00:00
source: agentmemory
session_id: 20260920_030430_a1574b
importance: 3
confidence: 1
---
# Summary

The agent read a config excerpt containing runtime retries, paste-collapsing settings, plugin toolsets, Bitwarden secret configuration, and MCP server definitions. The key architectural detail is that local agentmemory MCP is enabled against localhost:3111, while the remainder of the config and desktop-commander arguments were not shown.

## Facts
- Read lines 848-877 of a 1109-line, 26872-byte YAML config; output was truncated, with continuation at offset 878.
- retries is 2; _config_version is 45; group_sessions_per_user is true.
- Bitwarden secrets are disabled; access_token_env is BWS_ACCESS_TOKEN, project_id and server_url are empty, cache_ttl_seconds is 300, override_existing is true, and auto_install is true.
- Paste collapse thresholds are 5, 5, and 2000 chars for paste_collapse_threshold, paste_collapse_threshold_fallback, and paste_collapse_char_threshold respectively.
- known_plugin_toolsets lists spotify for both cli and telegram.
- MCP server agentmemory is enabled, running /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs with AGENTMEMORY_URL=http://localhost:3111 and AGENTMEMORY_SECRET=${AGENTMEMORY_SECRET}.
- MCP server desktop-commander starts with command npx; its args are beyond the read range.

## Concepts
- YAML configuration
- MCP servers
- Bitwarden secrets management
- paste collapse thresholds
- plugin toolsets

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 3 · Confidence: 1_
