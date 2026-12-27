---
type: CommandRun
title: Verified Hermes CLI active profile and context7 configuration
description: Post-tool-call diagnostic confirming default profile is active with context7 enabled
resource: agentmemory://observation/obs_mtf9x469_801bff9774af
tags: ["Hermes CLI profile management", "YAML configuration", "MCP server configuration", "commandrun"]
timestamp: 2026-08-30T03:52:32.094259+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

Ran a three-part diagnostic to verify Hermes CLI state: confirmed the active_profile marker file is missing, `hermes profile list` marks `default` as active (◆), and the default profile's config.yaml has context7 enabled. This validates that the panel reads the correct profile configuration even without a marker file.

## Facts
- The active_profile marker file at /Users/davec/.hermes/active_profile does not exist
- `hermes profile list` shows `◆default` as the active profile
- The default profile config at /Users/davec/.hermes/profiles/default/config.yaml has context7.mcp_servers.enabled = True

## Concepts
- Hermes CLI profile management
- YAML configuration
- MCP server configuration

## Files
- `/Users/davec/.hermes/active_profile`
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
