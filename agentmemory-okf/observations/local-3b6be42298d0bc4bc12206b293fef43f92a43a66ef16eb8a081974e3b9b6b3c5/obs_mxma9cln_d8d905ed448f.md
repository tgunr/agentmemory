---
type: Search
title: Search for enabled-related logic in gateway/config.py
description: Examining platform enabled flags, streaming enabled, and explicit-enabled tracking
resource: agentmemory://observation/obs_mxma9cln_d8d905ed448f
tags: ["platform enabled flags", "streaming config", "config validation", "gateway config", "search"]
timestamp: 2026-12-13T20:15:15.467326+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A grep of gateway/config.py revealed the enabled-flag architecture: PlatformConfig defaults to disabled, StreamingConfig distinguishes explicit enabled from mode-derived enabled, and GatewayConfig validates token presence before allowing connections. This informs understanding of how platform enablement flows through config parsing and validation.

## Facts
- PlatformConfig.from_dict at line 554 coerces enabled via _coerce_bool(data.get("enabled"), False)
- StreamingConfig has globally_enabled (line 614) and enabled_for (line 618) methods; mode alias implies enabled unless explicit enabled provided
- GatewayConfig tracks connected platforms filtering by c.enabled at line 782
- Validation at lines 993-1009 disables platforms with empty or placeholder tokens
- persist_home_channel accepts enabled_if_new parameter to set enabled on new platforms
- ChannelOverride and HomeChannel also have from_dict methods at lines 456 and 486

## Concepts
- platform enabled flags
- streaming config
- config validation
- gateway config

## Files
- `gateway/config.py`

_Importance: 4 · Confidence: 1_
