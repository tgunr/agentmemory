---
type: CommandRun
title: Search tool_search/threshold_pct in Hermes codebase
description: Grep across hermes_cli and tools Python files to map the tool deferral bridge configuration
resource: agentmemory://observation/obs_mxz2f0aa_2dcb85af0882
tags: ["tool_search bridge", "deferred tools", "tool deferral config", "ToolSearchConfig", "MCP tools deferred", "listing token budget", "commandrun"]
timestamp: 2026-12-22T18:56:42.802864+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 2
confidence: 1
---
# Summary

The agent grepped the Hermes agent codebase for threshold_pct and tool_search to understand how the tool deferral bridge is configured. Results show a 5% default budget for the tool_search listing, controlled by ToolSearchConfig and the _DEFAULT_DEFERRED_TOOLS list. This mapping helps locate where deferred MCP/Python tool discovery and its token budget are implemented.

## Facts
- tools/deferral.py defines ToolSearchConfig with threshold_pct (float, 0..100) and listing_max_tokens default 4000; budget = min(listing_max_tokens, threshold_pct% of context)
- Default threshold_pct is 5.0, applied in config_defaults.py:1938 and clamped via max(0.0, min(100.0, ...)) in deferral.py:384
- tool_search, tool_describe and tool_call are bridge tools exposing deferred tools; core tools (tools.toolsets._HERMES_CORE_TOOLS) are not deferred
- Other references: hermes_cli/cli_info_mixin.py:456, hermes_cli/config_defaults.py:1927, hermes_cli/gateway_chat_listing.py:26, hermes_cli/plugins_activation_live.py:9, tools/calls.py:189/439, tools/deferral.py:446 (_DEFAULT_DEFERRED_TOOLS)
- Plugins defer MCP tools behind tool_search/tool_describe/tool_call; Python tools and system-prompt sections stay non-deferred

## Concepts
- tool_search bridge
- deferred tools
- tool deferral config
- ToolSearchConfig
- MCP tools deferred
- listing token budget

## Files
- `tools/deferral.py`
- `hermes_cli/config_defaults.py`
- `tools/calls.py`

_Importance: 2 · Confidence: 1_
