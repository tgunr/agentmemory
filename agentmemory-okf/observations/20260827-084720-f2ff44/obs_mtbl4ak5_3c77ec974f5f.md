---
type: Search
title: Search for platform configuration patterns
description: Searching gateway directory for platform-related logic
resource: agentmemory://observation/obs_mtbl4ak5_3c77ec974f5f
tags: ["platform configuration", "configuration overrides", "gateway architecture", "search"]
timestamp: 2026-08-27T13:54:58.034523+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

The search identified how different gateway components (relay, display, authz) access platform-specific configurations. This establishes the pattern for how platform-specific overrides and settings are resolved throughout the gateway service.

## Facts
- Found 227 matches related to platform configuration patterns.
- Patterns included 'def build_platforms', 'platforms.get(', and 'PlatformConfig('.
- Logic for platform overrides and retrieval is spread across relay, display_config, runtime_footer, and authz_mixin.

## Concepts
- platform configuration
- configuration overrides
- gateway architecture

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/relay/__init__.py`
- `/Users/davec/.hermes/hermes-agent/gateway/display_config.py`
- `/Users/davec/.hermes/hermes-agent/gateway/runtime_footer.py`
- `/Users/davec/.hermes/hermes-agent/gateway/authz_mixin.py`

_Importance: 5 · Confidence: 1_
