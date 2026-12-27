---
type: Search
title: Searched basic-memory config across Hermes profiles
description: Checked MCP server settings in main and profile configs
resource: agentmemory://observation/obs_mtg07pe0_8fe31129a8bb
tags: ["Hermes config", "MCP server", "basic-memory", "search"]
timestamp: 2026-08-30T16:08:36.164896+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

The grep inspected Hermes MCP configuration in the main config and all profile configs. basic-memory is enabled in the main and default profiles, disabled in the ai profile, and configured without a visible enabled flag in the cc profile.

## Facts
- Main config /Users/davec/.hermes/config.yaml enables basic-memory with command /Users/davec/.local/bin/basic-memory and arg mcp.
- Profile ai has basic-memory enabled false.
- Profile cc shows basic-memory configured with command /Users/davec/.local/bin/basic-memory and arg mcp; captured output does not show an enabled flag.
- Profile default has basic-memory enabled true.
- Main config has context7 enabled false and brave-search enabled false.

## Concepts
- Hermes config
- MCP server
- basic-memory

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
