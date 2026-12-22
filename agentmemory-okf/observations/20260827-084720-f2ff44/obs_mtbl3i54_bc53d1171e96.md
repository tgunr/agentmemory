---
type: Search
title: Searched gateway/run.py for platform and adapter patterns
description: post_tool_call hook, search_files with pattern matching platform/enabled/instantiate/BLUEBUBBLES/adapter functions
resource: agentmemory://observation/obs_mtbl3i54_bc53d1171e96
tags: ["gateway platform configuration", "compression progress notices", "raw text platforms", "gateway response sanitization", "platform value normalization", "search"]
timestamp: 2026-08-27T13:54:21.205430+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 4
confidence: 1
---
# Summary

A file search was run against gateway/run.py to locate platform-related functions and configuration patterns. The search surfaced key gateway functions for compression progress notices, raw-text platform detection, platform value normalization, and response sanitization, revealing how the gateway handles different chat surfaces and configuration-driven behavior. Results were truncated at 232 total matches, so additional matches may exist beyond the displayed window.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/gateway/run.py with pattern "def .*platform|enabled|PlatformConfig|instantiate|BLUEBUBBLES|adapter_for|get_adapter"
- Total match count: 232; results truncated
- Found _gateway_compression_progress_notices_enabled() at line 357: reads compression.progress_notices from gateway raw YAML config, default False, fail-closed, mtime-cached
- Found _GATEWAY_RAW_TEXT_PLATFORMS frozenset at line 386: {"local", "api_server", "webhook", "msgraph_webhook"}
- Found _gateway_surface_passes_raw_text(platform) at line 391: returns True only for programmatic/local surfaces that must keep raw text
- Found _gateway_platform_value(platform) at line 519: normalizes platform value from enums or raw strings via str(getattr(platform, "value", platform) or "").strip().lower()
- Found _sanitize_gateway_final_response(platform, text) at line 808: sanitizes final gateway replies before sending to chat surfaces (Telegram, WhatsApp, Discord, Slack, Signal, Matrix, plugin platforms)

## Concepts
- gateway platform configuration
- compression progress notices
- raw text platforms
- gateway response sanitization
- platform value normalization

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 4 · Confidence: 1_
