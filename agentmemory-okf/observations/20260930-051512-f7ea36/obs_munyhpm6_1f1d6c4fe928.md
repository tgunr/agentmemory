---
type: CommandRun
title: Viewed Hermes CLI config defaults for display and streaming settings
description: Lines 950-985 of hermes_cli/config_defaults.py inspected via sed
resource: agentmemory://observation/obs_munyhpm6_1f1d6c4fe928
tags: ["configuration defaults", "platform-specific streaming", "reasoning style rendering", "ephemeral system TTL", "runtime footer", "status bar fields", "commandrun"]
timestamp: 2026-09-30T10:22:15.532926+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 4
confidence: 1
---
# Summary

An agent inspected configuration defaults in hermes_cli/config_defaults.py to understand display rendering options, platform-specific streaming behavior, ephemeral notice TTL, runtime footer configuration, and status bar field visibility. This reveals how Hermes controls per-platform UI differences and streaming flicker behavior across Telegram, Discord, Slack, and WeCom.

## Facts
- reasoning_style is set to "code" (💭 fenced block); alternatives include "blockquote" ("> ") and "subtext" ("-# " Discord grey text)
- ephemeral_system_ttl is 0 (disabled); auto-deletes EphemeralReply system notices after N seconds where supported (Telegram only)
- Platform streaming overrides: telegram=True, discord=False, slack=False, wecom=True; global streaming.enabled still gates everything
- runtime_footer is disabled (enabled=False) with fields ["model", "context_pct", "cwd"]
- status_bar fields is empty ([]), meaning default set of fields will show
- File path: ~/.hermes/hermes-agent/hermes_cli/config_defaults.py

## Concepts
- configuration defaults
- platform-specific streaming
- reasoning style rendering
- ephemeral system TTL
- runtime footer
- status bar fields

## Files
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 4 · Confidence: 1_
