---
type: Search
title: Search for profile routing and adapter profile references
description: Identifying usage of bot_profile and gateway.profile_routes
resource: agentmemory://observation/obs_mucxbcjd_9321bcff11d4
tags: ["profile routing", "adapter profile", "bot_profile", "authorization middleware", "gateway.profile_routes", "search"]
timestamp: 2026-09-22T17:03:51.093031+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 6
confidence: 1
---
# Summary

Performed a codebase-wide search for profile-related keywords to understand the routing and authorization architecture. Discovered how gateway.profile_routes and adapter_profiles are utilized across the gateway, CLI, and documentation.

## Facts
- gateway.profile_routes maps (platform, user_id, guild_id, chat_id, thread_id) to profiles
- bot_profile determines which bot a route applies to (default: agent:main)
- authz_mixin.py heavily uses adapter_profile for authorization logic and policy enforcement
- profile_routing.py implements conjunctive matching where highest additive specificity wins

## Concepts
- profile routing
- adapter profile
- bot_profile
- authorization middleware
- gateway.profile_routes

## Files
- `~/.hermes/hermes-agent/gateway/authz_mixin.py`
- `~/.hermes/hermes-agent/gateway/profile_routing.py`
- `~/.hermes/hermes-agent/gateway/run_voice.py`
- `~/.hermes/hermes-agent/hermes_cli/profile_channels.py`
- `~/.hermes/hermes-agent/website/docs/developer-guide/multiplexing-gateway.md`

_Importance: 6 · Confidence: 1_
