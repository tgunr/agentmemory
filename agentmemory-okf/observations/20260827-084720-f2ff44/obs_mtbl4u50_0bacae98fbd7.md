---
type: Search
title: Search for platform enablement logic in run.py
description: Searching for patterns related to platform configuration and enabled flags
resource: agentmemory://observation/obs_mtbl4u50_0bacae98fbd7
tags: ["feature flags", "platform configuration", "plugin enablement", "conditional execution", "search"]
timestamp: 2026-08-27T13:55:23.409841+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

The search identifies how various features (open policy, Teams plugin, thinking progress, and streaming) are enabled or disabled via configuration objects. This helps map out the feature flag architecture in the gateway's main execution loop.

## Facts
- Searched for patterns like `def _connect_platforms`, `platform.enabled`, and `cfg.enabled`.
- Found `_own_policy_open_startup_violation` iterates over `config.platforms` and checks `platform_config.enabled` (lines 2734-2736).
- Found `_teams_pipeline_plugin_enabled` checks for "teams_pipeline" in a plugins enabled list (lines 3634-3640).
- Found logic for `_thinking_enabled` and `tool_progress_enabled` in event handling (lines 4381-4410).
- Found `_streaming_enabled` logic involving `_scfg.enabled` (lines 5442-5447).

## Concepts
- feature flags
- platform configuration
- plugin enablement
- conditional execution

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
